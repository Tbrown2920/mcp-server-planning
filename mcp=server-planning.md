# Model Context Protocol (MCP) Server Planning Document: Clinical Adverse Event Monitor
## Overview
Building upon the **Clinical Adverse Event Monitor** planned in Module 4: Assignment 3, this document outlines how to build a **Model Context Protocol (MCP) Server**. An AI model cannot safely look directly at a live clinical database or parse massive raw files from external websites without risking context errors or security gaps. Instead, the MCP server sits in the middle as a standardized bridge. It takes the underlying web calls from our Flask RESTful API (running on port `8060`) and turns them into clear, validated instructions (**Tools**, **Resources**, and **Prompts**) that an AI client can use safely over JSON-RPC.

---

## a. Underlying API Selection & Full CRUD Extension

### Public API Selection
* **Chosen Public API:** **OpenFDA Drug Adverse Event API** (`https://fda.gov`).
* **Purpose & Why It Fits an AI Model:** This public system collects medication safety and adverse reaction reports sent in by healthcare providers, patients, and drug manufacturers. It is a great fit for AI integration because clinical safety questions rely on clear search filters (like looking up a specific medication name) and organized data fields. Raw OpenFDA files contain huge amounts of extra background data that can overwhelm an AI's memory window. Our Flask middleware cleans up and trims those records first so the MCP server only passes useful, structured safety data to the AI.
* **REST Principles (Resource Identification & Statelessness):**
  * **Resource Identification:** Every clinical record type has its own clear, versioned web path under `/api/v1/` (such as `/api/v1/adverse-events` for external OpenFDA lookups and `/api/v1/local-logs` for internal safety notes). This lets different systems find exact records without confusion.
  * **Statelessness:** Each web request stands completely on its own. Neither the Flask backend nor the MCP server keeps background tracking memory between calls—every request carries all the details needed to run independently (Fielding et al., 2022).

### Extended Full-CRUD RESTful API Contract
In Module 4, our Flask middleware only supported reading external reports (`GET`) and creating local safety notifications (`POST`). To support full lifecycle management of local clinical logs—matching the Flask Notes API design—we extend `http://localhost:8060/api/v1` to include all four **CRUD** operations (`GET`, `POST`, `PUT`, `DELETE`):

| CRUD Operation | HTTP Method | Endpoint | What It Does | Status Codes |
| :--- | :--- | :--- | :--- | :--- |
| **Read (External)** | `GET` | `/api/v1/adverse-events?drug={name}&limit={n}` | Pulls matching medication reaction reports from OpenFDA and standardizes dates and severity flags. | `200 OK`, `400 Bad Request`, `502 Bad Gateway` |
| **Create (Local)** | `POST` | `/api/v1/local-logs` | Saves a new audit-ready local safety notification in SQLite. Checks a unique tracking key so delayed double-clicks do not create duplicate entries. | `201 Created`, `400 Bad Request`, `500 Internal Server Error` |
| **Read (Local)** | `GET` | `/api/v1/local-logs` & `/api/v1/local-logs?query={term}` | Lists all saved local clinical logs or searches them using wildcard text (like `*aspirin*`). Also includes `/api/v1/local-logs/latest` to grab the newest entry. | `200 OK`, `500 Internal Server Error` |
| **Update (Local)** | `PUT` | `/api/v1/local-logs/<int:log_id>` | Updates the clinical notes on an existing local safety log using its database ID number. | `200 OK`, `400 Bad Request`, `404 Not Found` |
| **Delete (Local)** | `DELETE` | `/api/v1/local-logs/<int:log_id>` | Deletes a mistaken or resolved local safety log by its ID number and confirms what was removed. | `200 OK`, `404 Not Found` |

---

## b. MCP Capability Mapping

### MCP Protocol & Transport Principles
* **JSON-RPC 2.0 Standard:** All messages between the AI application (MCP Host/Client) and the MCP Server follow the **JSON-RPC 2.0** format. Every request uses a standard structure with a method name (`tools/call`, `resources/read`, `prompts/get`), input parameters, and a matching `result` or `error` reply.
* **Transport Layer (`streamable-http`):** While `stdio` works well for basic local terminal testing on one machine, this server uses **`streamable-http`** at `http://localhost:8000/mcp`. `streamable-http` runs over standard web connections with streaming support, which allows AI tools (like LM Studio, Claude Desktop, or the MCP Inspector) to connect cleanly over HTTP without being locked to a single command-line session.
* **Structured Resource URIs:** Read-only data uses clear custom addresses (`clinical://logs/latest` and `clinical://guidelines/redaction-policy`) so the AI model can locate and read specific pieces of context without triggering any changes to the database.

### 1. Tools (`@mcp.tool()`)
Tools are actions the AI model is allowed to run when a user asks to look up drug reactions or manage local safety logs:

1. **`search_fda_adverse_events(drug_name: str, limit: int = 5) -> str`**
   * **Maps to:** `GET /api/v1/adverse-events?drug={drug_name}&limit={limit}`
   * **Inputs & Return Type:** Takes `drug_name` (required text) and `limit` (optional number from `1` to `25`, defaulting to `5`). Returns a clean text summary of matching OpenFDA reactions, severity flags, and report dates.
2. **`create_clinical_log(patient_id: str, patient_age: int, drug_name: str, narrative_notes: str = "") -> str`**
   * **Maps to:** `POST /api/v1/local-logs`
   * **Inputs & Return Type:** Takes `patient_id` (required letters/numbers, max 40 characters), `patient_age` (required whole number `0–120`), `drug_name` (required text), and `narrative_notes` (optional text). Returns a confirmation message or a clear validation warning.
3. **`read_clinical_logs(query: str = "") -> str`**
   * **Maps to:** `GET /api/v1/local-logs` or `GET /api/v1/local-logs?query={query}`
   * **Inputs & Return Type:** Takes an optional search string (such as `*aspirin*`). Returns a numbered text list of matching local clinical logs.
4. **`update_clinical_log(log_id: int, updated_notes: str) -> str`**
   * **Maps to:** `PUT /api/v1/local-logs/{log_id}`
   * **Inputs & Return Type:** Takes `log_id` (required positive integer) and `updated_notes` (required text). Returns a message confirming the update or noting that the ID was not found.
5. **`delete_clinical_log(log_id: int) -> str`**
   * **Maps to:** `DELETE /api/v1/local-logs/{log_id}`
   * **Inputs & Return Type:** Takes `log_id` (required positive integer). Returns a confirmation message showing the deleted log or an error if the ID does not exist.

### 2. Resources (`@mcp.resource()`)
Resources are read-only data links that give the AI background context without letting it change or delete anything:

1. **`clinical://logs/latest` (`get_latest_clinical_log() -> str`)**
   * **Maps to:** `GET /api/v1/local-logs/latest`
   * **Purpose:** Pulls only the single newest local safety log so the AI can check the most recent entry right away without loading the whole table.
2. **`clinical://guidelines/redaction-policy` (`get_redaction_policy() -> str`)**
   * **Maps to:** `GET /api/v1/metadata/policy`
   * **Purpose:** Loads our HIPAA-aligned privacy and allow-list rules into the AI's context so it knows how to handle patient tracking IDs safely.

### 3. Prompts (`@mcp.prompt()`)
Prompts are built-in instruction templates that guide the AI on how to ask for details and organize its answers:

1. **`adverse_event_intake_prompt(drug_name: str) -> str`**
   * **Purpose:** Tells the AI to ask the clinician for all required fields (`patient_id`, `patient_age`, `drug_name`, and `narrative_notes`) in the right format before calling `create_clinical_log`.
2. **`clinical_safety_summary_prompt() -> str`**
   * **Purpose:** Pulls all current local logs via `GET /api/v1/local-logs` and wraps them in a standard template asking the AI to highlight severe reactions and summarize patterns cleanly.

---

## c. Interaction Data Flow & Decorator Implementation

### Step-by-Step Communication Flow
1. **Connection & Discovery:** The AI Host (such as LM Studio, Claude Desktop, or the MCP Inspector) connects to `http://localhost:8000/mcp` over `streamable-http` and uses JSON-RPC (`initialize` and `tools/list`) to see which tools, resources, and prompts are available.
2. **Input Schema Validation:** When the user asks to check a medication or save a safety note, the AI picks the right `@mcp.tool()` and sends a JSON-RPC `tools/call` message. FastMCP checks the incoming data types against our Python type hints first, and our function runs boundary checks (like verifying `patient_age` is between `0` and `120`) before calling the Flask API.
3. **Stateless Async Web Call:** Inside the tool function, an asynchronous HTTP client (`httpx.AsyncClient`) sends an independent request to our Flask middleware (`http://localhost:8060/api/v1/...`). The MCP server does not save session memory between calls—every request runs completely on the parameters sent in that moment.
4. **Formatting & Returning Results:** The MCP server unpacks the JSON reply from Flask, turns it into a clean, readable text summary, and sends it back to the AI client over JSON-RPC.

### Decorator Implementation & Async HTTP Example
The Python snippet below shows how `@mcp.tool()` sets up the tool description, validates inputs, makes an asynchronous `httpx` request to the Flask API, and catches errors cleanly:

'''python
import httpx
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Clinical Adverse Event Monitor")
BASE_URL = "http://localhost:8060/api/v1"

@mcp.tool()
async def search_fda_adverse_events(drug_name: str, limit: int = 5) -> str:
    """
    Search the clinical REST API for OpenFDA adverse medication reaction reports.
    
    Args:
        drug_name: Generic or brand medication name (for example, 'aspirin').
        limit: Number of records to return (between 1 and 25).
"""
    if not drug_name or not drug_name.strip():
        return "Validation Error: Please provide a medication name before searching."
    if not (1 <= limit <= 25):
        return "Validation Error: 'limit' must be a number between 1 and 25."

    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(
                f"{BASE_URL}/adverse-events",
                params={"drug": drug_name.strip(), "limit": limit}
            )
            response.raise_for_status()
            data = response.json()

        events = data if isinstance(data, list) else data.get("results", [])
        if not events:
            return f"No OpenFDA adverse event records found for '{drug_name}'."

        lines = [
            f"- Report {i + 1}: Reaction='{ev.get('reaction', 'Unknown')}', "
            f"Serious={ev.get('serious', 'N/A')}, Date={ev.get('receivedate', 'N/A')}"
            for i, ev in enumerate(events)
        ]
        return f"OpenFDA Adverse Events for {drug_name}:\n" + "\n".join(lines)

    except httpx.HTTPStatusError as exc:
        return (
            f"API Error (HTTP {exc.response.status_code}): "
            f"The clinical REST service could not finish the request. Check the drug name and try again."
        )
    except httpx.RequestError:
        return "Connection Error: Could not reach Flask REST API on port 8060. Make sure app.py is running."
 
```
### Dynamic Context & Error Handling
•	Mapping JSON to Readable Context: Raw JSON from OpenFDA and Flask is unpacked inside the MCP tool and turned into a short, structured text list. This keeps key details (reaction name, seriousness flag, normalized date, and log ID) easy for the AI to read without cluttering its prompt window.
•	Handling Server Errors Gracefully: If the Flask API or OpenFDA returns a 404 or 500 error—or if the Flask server is turned off—the try/except block catches the failure (httpx.HTTPStatusError or httpx.RequestError). Instead of crashing with raw Python error tracebacks, the tool returns a plain-English error string so the AI can explain what went wrong to the user and suggest fixing the input or checking the backend server.
________________________________________
## d. Prompt Context, Parameter Extraction & Resource Safety
### Gathering Inputs Through @mcp.prompt()
In a standard web app, an HTML form forces users to fill out required boxes before clicking submit. In an AI chat interface, @mcp.prompt() handles that job by guiding the conversation so the AI collects every required detail before calling a tool:
•	adverse_event_intake_prompt Flow: When used, this prompt instructs the AI to confirm four values with the user before calling create_clinical_log:
1.	Patient Identifier (patient_id): Letters and numbers only, capped at 40 characters to match our database field limit.
2.	Patient Age (patient_age): A whole number checked between 0 and 120.
3.	Medication Name (drug_name): Required medication text.
4.	Clinical Narrative Notes (narrative_notes): Optional text for extra observations.
### Input Validation & Self-Correction Inside Tools
If the AI passes invalid values into a tool, our validation rules stop the request before it ever reaches the Flask database:
•	Validation Checks: Confirms patient_id is alphanumeric and <= 40 characters, patient_age is between 0 and 120, and drug_name is not blank.
•	Helpful Correction Replies: When an input fails, the tool returns a plain message telling the AI exactly what needs to be fixed (for example: "Validation Error: patient_age must be between 0 and 120 (received 145). Please ask the user to verify the age and try again.").
•	Privacy & Allow-List Logging: Following HIPAA privacy safeguards and OWASP secure logging practices, diagnostic server logs use an allow-list rule. Only generic log IDs and HTTP status codes are written to tracking logs—patient identifiers and clinical notes are stripped out so sensitive data never leaks during troubleshooting (OWASP Foundation, 2023).
### Resource Safety & Separation of Concerns
Keeping prompts, resources, and tools separate protects the database from accidental edits:
•	Prompts (@mcp.prompt()) only ask and organize: They build text instructions to gather missing details from the user and never run POST, PUT, or DELETE requests.
•	Resources (@mcp.resource()) are strictly read-only: URIs like clinical://logs/latest only connect to safe GET routes and cannot alter saved records.
•	Tools (@mcp.tool()) control all database changes: Any action that adds, edits, or deletes a record (create_clinical_log, update_clinical_log, delete_clinical_log) lives inside a validated @mcp.tool(), allowing the MCP Host to require user approval before changing data.
•	This architecture also aligns with NIST's 2026 AI Agent Identity and Access Management Design Tenets, which require enforcing least-privilege boundaries and access validation outside the language model itself rather than relying on model prompts alone. In a live clinical deployment beyond localhost testing, the streamable-http transport would also be secured with HTTPS/TLS following NIST's December 2026 cryptographic security guidance.

________________________________________
## e. Technology Stack
•	MCP SDK & Server Framework: Python 3.10+ using the official MCP Python SDK (mcp[cli]) and FastMCP to register @mcp.tool, @mcp.resource, and @mcp.prompt endpoints over JSON-RPC 2.0.
•	Transport Layer: streamable-http (powered by uvicorn / Starlette inside FastMCP) running on http://localhost:8000/mcp.
•	HTTP Client Library: httpx (httpx.AsyncClient) for asynchronous GET, POST, PUT, and DELETE calls to the local Flask REST API.
•	Underlying REST Backend: Python Flask (Blueprint versioned at /api/v1 on port 8060) connected to SQLite3 for local clinical safety logs and the OpenFDA Drug Adverse Event API for public reaction data.
•	Environment & Testing Tools: uv for managing the Python virtual environment (uv init, uv add fastmcp mcp[cli] httpx), cURL for testing the Flask CRUD endpoints directly, and @modelcontextprotocol/inspector (npx) plus LM Studio / Claude Desktop (client_config.json) for testing MCP tools, resources, and prompts.
________________________________________
## f. Implementation Steps
1.	Project Setup & Environment Configuration
o	Create a new public GitHub repository named mcp-server-planning and set up a local project folder (mkdir mcp-server-clinical-monitor && cd mcp-server-clinical-monitor).
o	Initialize the Python environment using uv init . and install the MCP dependencies (uv add fastmcp "mcp[cli]" httpx).
2.	Extend & Test the Underlying Flask CRUD API
o	Update the Module 4 Flask service (app.py on http://127.0.0.1:8060/api/v1) to include all four CRUD operations (GET /adverse-events, POST /local-logs, GET /local-logs, PUT /local-logs/<id>, DELETE /local-logs/<id>, and GET /local-logs/latest).
o	Run cURL commands against each route to confirm proper HTTP status codes (200, 201, 400, 404).
3.  Build the @mcp.tool() Functions
o	Create main.py with mcp = FastMCP("Clinical Adverse Event Monitor") and implement search_fda_adverse_events, create_clinical_log, read_clinical_logs, update_clinical_log, and delete_clinical_log using httpx.AsyncClient and input validation rules.
4. Add @mcp.resource() Endpoints for Read-Only Context
o	Register @mcp.resource("clinical://logs/latest") and @mcp.resource("clinical://guidelines/redaction-policy") so the AI can read the newest entry and privacy rules safely.
5.  Create @mcp.prompt() Templates
o	Add @mcp.prompt() functions for adverse_event_intake_prompt and clinical_safety_summary_prompt to guide user intake and safety summaries.
6.	Integration Testing with MCP Inspector & Host Clients
o	Run the Flask backend on port 8060 and start the MCP server on port 8000 (mcp.run(transport="streamable-http")).
o	Test every tool, resource, prompt, and validation error message using npx @modelcontextprotocol/inspector --transport streamable-http http://localhost:8000/mcp and a client_config.json connection in LM Studio or Claude Desktop.
7.	Final Review & GitHub Submission
o	Review mcp-server-planning.md against all assignment requirements, commit the file to the mcp-server-planning GitHub repository, and submit the public repository link.
________________________________________
## References
•	Fielding, R., Nottingham, M., & Reschke, J. (2022). HTTP Semantics (RFC 9110). Internet Engineering Task Force (IETF). https://rfc-editor.org
•	Klyne, G., & Newman, C. (2002). Date and Time on the Internet: Timestamps (RFC 3339). Internet Engineering Task Force (IETF). https://rfc-editor.org
•	Model Context Protocol. (2025). Model Context Protocol Specification & Python SDK Documentation. Linux Foundation. https://modelcontextprotocol.io
•	National Institute of Standards and Technology (NIST). (2026, December 3). NIST Statement on Implications of Recent Research on Cryptographic Security. U.S. Department of Commerce. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security 
•	OWASP Foundation. (2023). OWASP Logging Cheat Sheet. https://owasp.org
•	U.S. Food and Drug Administration. (2025). OpenFDA Drug Adverse Event API Documentation. https://fda.gov

