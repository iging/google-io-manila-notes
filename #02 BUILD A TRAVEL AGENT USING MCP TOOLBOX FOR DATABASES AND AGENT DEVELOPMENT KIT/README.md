# Build a Travel Agent using MCP Toolbox for Databases and Agent Development Kit (ADK)

## Table of Contents

1. [Introduction](#introduction)
2. [Before You Begin](#before-you-begin)
3. [Create a Cloud SQL Instance](#create-a-cloud-sql-instance)
4. [Prepare the Hotels Database](#prepare-the-hotels-database)
5. [Setup MCP Toolbox for Databases](#setup-mcp-toolbox-for-databases)
6. [Writing our Agent with Agent Development Kit (ADK)](#writing-our-agent-with-agent-development-kit-adk)
7. [Connecting our Agent to Tools](#connecting-our-agent-to-tools)
8. [Deploying MCP Toolbox and Agent to Cloud Run (Optional)](#deploying-mcp-toolbox-and-agent-to-cloud-run-optional)
9. [Cleanup](#cleanup)
10. [Congratulations](#congratulations)

---

## Introduction

- **Event:** Google Developer Group IO Manila

- **Topic Speaker:** Punsiri Boonyakiat

- **About this codelab:**
  _Last updated: Jul 7, 2025_
  _Written by: Romin Irani and Jack Wotherspoon_

In this codelab, you'll build a travel agent using the Agent Development Kit (ADK) and the MCP Toolbox for Databases. You'll:

- Provision a Cloud SQL for PostgreSQL database with hotel data.
- Set up the MCP Toolbox for Databases to access your data.
- Design and develop an agent using ADK that can answer user queries about hotels.
- Test your agent locally and (optionally) deploy it to Google Cloud Run.

**What you'll do:**

- Design, build, and deploy an agent that answers user queries about hotels by location or name.

**What you'll learn:**

- How to provision and populate a Cloud SQL for PostgreSQL database.
- How to set up MCP Toolbox for Databases.
- How to design and develop an agent using ADK.
- How to test and (optionally) deploy your agent and toolbox to the cloud.

**What you'll need:**

- Chrome web browser
- Gmail account
- Google Cloud project with billing enabled
- Basic Python code reading skills (no deep Python knowledge required)

---

## Before You Begin

1. **Create a Google Cloud project** (or select an existing one).
2. **Enable billing** for your project.
3. **Activate Cloud Shell** in the Google Cloud Console.
4. **Authenticate and set your project:**
   ```bash
   gcloud auth list
   gcloud config list project
   gcloud config set project <YOUR_PROJECT_ID>
   ```
5. **Enable required APIs:**
   ```bash
   gcloud services enable cloudresourcemanager.googleapis.com \
                          servicenetworking.googleapis.com \
                          run.googleapis.com \
                          cloudbuild.googleapis.com \
                          cloudfunctions.googleapis.com \
                          aiplatform.googleapis.com \
                          sqladmin.googleapis.com \
                          compute.googleapis.com
   ```

---

## Create a Cloud SQL Instance

You'll use Google Cloud SQL for PostgreSQL to store hotel data.

- **Create the instance:**
  ```bash
  gcloud sql instances create hoteldb-instance \
    --database-version=POSTGRES_15 \
    --tier db-g1-small \
    --region=us-central1 \
    --edition=ENTERPRISE \
    --root-password=postgres
  ```
- Wait for the instance to be created (about 3-5 minutes).

---

## Prepare the Hotels Database

1. **Access Cloud SQL Studio** via the Cloud Console.
2. **Authenticate** (user: postgres, password: postgres).
3. **Create the hotels table:**
   ```sql
   CREATE TABLE hotels(
     id            INTEGER NOT NULL PRIMARY KEY,
     name          VARCHAR NOT NULL,
     location      VARCHAR NOT NULL,
     price_tier    VARCHAR NOT NULL,
     checkin_date  DATE    NOT NULL,
     checkout_date DATE    NOT NULL,
     booked        BIT     NOT NULL
   );
   ```
4. **Insert sample data:**
   ```sql
   INSERT INTO hotels(id, name, location, price_tier, checkin_date, checkout_date, booked)
   VALUES
    (1, 'Hilton Basel', 'Basel', 'Luxury', '2024-04-20', '2024-04-22', B'0'),
    (2, 'Marriott Zurich', 'Zurich', 'Upscale', '2024-04-14', '2024-04-21', B'0'),
    (3, 'Hyatt Regency Basel', 'Basel', 'Upper Upscale', '2024-04-02', '2024-04-20', B'0'),
    (4, 'Radisson Blu Lucerne', 'Lucerne', 'Midscale', '2024-04-05', '2024-04-24', B'0'),
    (5, 'Best Western Bern', 'Bern', 'Upper Midscale', '2024-04-01', '2024-04-23', B'0'),
    (6, 'InterContinental Geneva', 'Geneva', 'Luxury', '2024-04-23', '2024-04-28', B'0'),
    (7, 'Sheraton Zurich', 'Zurich', 'Upper Upscale', '2024-04-02', '2024-04-27', B'0'),
    (8, 'Holiday Inn Basel', 'Basel', 'Upper Midscale', '2024-04-09', '2024-04-24', B'0'),
    (9, 'Courtyard Zurich', 'Zurich', 'Upscale', '2024-04-03', '2024-04-13', B'0'),
    (10, 'Comfort Inn Bern', 'Bern', 'Midscale', '2024-04-04', '2024-04-16', B'0');
   ```
5. **Validate the data:**
   ```sql
   SELECT * FROM hotels;
   ```

---

## Setup MCP Toolbox for Databases

**What is MCP Toolbox?**

- An open-source server for databases, designed for secure, high-performance, and observable access to your data.
- Handles connection pooling, authentication, and more.
- Lets you define tools (SQL queries) and group them into toolsets for your agents.

**Steps:**

1. **Create a folder and download the toolbox binary:**
   ```bash
   mkdir mcp-toolbox
   cd mcp-toolbox
   export VERSION=0.8.0
   curl -O https://storage.googleapis.com/genai-toolbox/v$VERSION/linux/amd64/toolbox
   chmod +x toolbox
   ```
2. **Create a `tools.yaml` configuration file:**
   - Define your Cloud SQL source and tools (see example in the codelab).
3. **Start the MCP Toolbox server:**
   ```bash
   ./toolbox --tools-file "tools.yaml"
   ```
4. **Test the server:**
   - Use Cloud Shell Web Preview on port 5000.
   - Visit `/api/toolset` to see your tools.

---

## Writing our Agent with Agent Development Kit (ADK)

**What is ADK?**

- A toolkit for building AI agents that can use tools, interact with users, and be deployed locally or in the cloud.

**Steps:**

1. **Create a folder and set up a Python virtual environment:**
   ```bash
   mkdir my-agents
   cd my-agents
   python -m venv .venv
   source .venv/bin/activate
   ```
2. **Install ADK and toolbox dependencies:**
   ```bash
   pip install google-adk toolbox-core
   ```
3. **Create a new agent app:**
   ```bash
   adk create hotel-agent-app
   ```
   - Choose Gemini model, Vertex AI backend, and enter your project/region.
4. **Review generated files:**
   - `.env` (set your project and region)
   - `agent.py` (your agent's logic)
5. **Modify `agent.py` to specialize your agent:**
   - Update the agent's name, description, and instructions as needed.
6. **Test the agent locally:**
   ```bash
   adk web
   # or
   adk run hotel-agent-app
   ```
   - Interact with your agent via web UI or CLI.

---

## Connecting our Agent to Tools

- Use the `toolbox_core` Python package to connect your agent to the MCP Toolbox server.
- Load your toolset and pass it to the agent.

**Example `agent.py` snippet:**

```python
from google.adk.agents import Agent
from toolbox_core import ToolboxSyncClient

toolbox = ToolboxSyncClient("http://127.0.0.1:5000")
tools = toolbox.load_toolset('my_first_toolset')

root_agent = Agent(
    name="hotel_agent",
    model="gemini-2.0-flash",
    description="Agent to answer questions about hotels in a city or hotels by name.",
    instruction="You are a helpful agent who can answer user questions about the hotels in a specific city or hotels by name. Use the tools to answer the question",
    tools=tools,
)
```

- Test your agent again to see it answer real hotel queries using your database.

---

## Deploying MCP Toolbox and Agent to Cloud Run (Optional)

**Why deploy?**

- Make your agent and toolbox accessible from anywhere, not just your local environment.

**Deploy MCP Toolbox to Cloud Run:**

1. Set up service account and permissions.
2. Upload `tools.yaml` as a secret.
3. Deploy using the latest container image.
4. Note the public service URL for your toolbox.

**Deploy Agent App to Cloud Run:**

1. Update your agent to use the Cloud Run toolbox URL.
2. Create a `requirements.txt` with dependencies.
3. Set environment variables for your project and app.
4. Deploy using `adk deploy cloud_run`.
5. Access your agent via the provided service URL.

---

## Cleanup

To avoid ongoing charges, delete your resources:

- **Delete Cloud Run services:**
  ```bash
  gcloud run services delete toolbox --platform=managed --region=${REGION} --project=${PROJECT_ID} --quiet
  gcloud run services delete hotels-service --platform=managed --region=${REGION} --project=${PROJECT_ID} --quiet
  ```
- **Delete Cloud SQL instance:**
  ```bash
  gcloud sql instances delete hoteldb-instance
  ```

---

## Congratulations

You've successfully built and (optionally) deployed a travel agent using the Agent Development Kit (ADK) and MCP Toolbox for Databases! 🎉

**References:**

- [Agent Development Kit Docs](https://google.github.io/adk-docs/)
- [MCP Toolbox for Databases](https://github.com/google/generative-ai-toolbox)
- [Cloud SQL for PostgreSQL](https://cloud.google.com/sql/docs/postgres)
