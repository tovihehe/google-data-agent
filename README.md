# Sample Agent

## Introduction

This project demonstrates how to deploy a custom conversational agent using Google’s AI Development Kit (ADK). The agent answers questions about the **current weather** and **local time** in **New York**. It is designed for fast deployment via **Google Cloud Run**, and supports session-based interactions via API.

---

## 🚀 Getting Started

Follow these steps to get the agent running on your system or Cloud Run environment.

### 1. Project Structure

```
your-project-directory/
├── multitool_agent/
│   ├── __init__.py
│   ├── agent.py            # The LLM agent definition
│   └── .env                # Local environment variables (see below)
├── main.py                 # FastAPI application entry point
├── requirements.txt        # Python dependencies
└── Dockerfile              # Container build instructions
```

### 2. Environment Configuration

Inside `multitool_agent/`, create a `.env` file:

```env
GOOGLE_API_KEY=
GOOGLE_GENAI_USE_VERTEXAI=FALSE
```

These variables configure access to GenAI services. If you're not using Vertex AI, keep `GOOGLE_GENAI_USE_VERTEXAI=FALSE`.
---

## 🧱 Build and Test

### Install dependencies locally:

```bash
pip install -r requirements.txt
```

### Run locally:

```bash
uvicorn main:app --reload --port 8080
```

### Test via cURL (locally or deployed):

```bash
curl -X POST http://localhost:8080/apps/multitool_agent/users/user_123/sessions/session_1 \
  -H "Content-Type: application/json"
```

```bash
curl -X POST -H "Authorization: No auth" \
    http://localhost:8080/run \
    -H "Content-Type: application/json" \
    -d '{
        "app_name": "multitool_agent",
        "user_id": "user_123",
        "session_id": "session_1",
        "new_message": {
        "role": "user",
        "parts": [{
            "text": "What is the weather in New York?"
        }]
        },
        "streaming": false
    }'
```

---

## ☁️ Deploying to Cloud Run

### 1. Set environment variables:

```bash
export GOOGLE_CLOUD_PROJECT=your-project-id
export GOOGLE_CLOUD_LOCATION=us-central1
export GOOGLE_GENAI_USE_VERTEXAI=True
```

### 2. Authenticate and install SDK (if not already):

Follow instructions here: [https://cloud.google.com/sdk/docs/install](https://cloud.google.com/sdk/docs/install)

### 3. Deploy using `gcloud`:

```bash
gcloud run deploy weather-service \
  --source . \
  --region $GOOGLE_CLOUD_LOCATION \
  --project $GOOGLE_CLOUD_PROJECT \
  --allow-unauthenticated \
  --set-env-vars="GOOGLE_CLOUD_PROJECT=$GOOGLE_CLOUD_PROJECT,GOOGLE_CLOUD_LOCATION=$GOOGLE_CLOUD_LOCATION,GOOGLE_GENAI_USE_VERTEXAI=$GOOGLE_GENAI_USE_VERTEXAI"
```

> ☑️ For demo purposes, this guide uses `--allow-unauthenticated` to expose the API publicly. For production, remove that flag.

---

## 🧪 Testing the Agent (Cloud Run)

### Step 1: Set your Cloud Run URL:

```bash
export APP_URL="https://your-cloud-run-url.a.run.app"
```

### Step 2: (Optional) Get identity token:

```bash
export TOKEN=$(gcloud auth print-identity-token)
```

### Step 3: Initialize session:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" \
  $APP_URL/apps/multitool_agent/users/user_123/sessions/session_1 \
  -H "Content-Type: application/json"
```

### Step 4: Ask a question:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" \
  $APP_URL/run \
  -H "Content-Type: application/json" \
  -d '{
    "app_name": "multitool_agent",
    "user_id": "user_123",
    "session_id": "session_1",
    "new_message": {
      "role": "user",
      "parts": [{
        "text": "What is the weather in New York?"
      }]
    },
    "streaming": false
  }'
```

---

## 📬 Try it in Postman

1. **POST** to:
   `https://your-cloud-run-url.a.run.app/apps/multitool_agent/users/user_123/sessions/session_1`

2. Then **POST** to:
   `https://your-cloud-run-url.a.run.app/run`

   with body:

```json
{
  "app_name": "multitool_agent",
  "user_id": "user_123",
  "session_id": "session_1",
  "new_message": {
    "role": "user",
    "parts": [
      {
        "text": "what is the weather in new york"
      }
    ]
  },
  "streaming": false
}
```

---

## 📚 References & Resources

* [Google ADK Quickstart](https://google.github.io/adk-docs/get-started/quickstart/#run-your-agent)
* [Deploy to Cloud Run](https://google.github.io/adk-docs/deploy/cloud-run/#project-structure)
* [FastAPI CORS Configuration](https://fastapi.tiangolo.com/tutorial/cors/#use-corsmiddleware)

