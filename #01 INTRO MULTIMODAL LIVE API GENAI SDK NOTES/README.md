# Google Developer Group IO Manila: Intro to MultiModal Live API & GenAI SDK

## Table of Contents

1. [Event Summary](#event-summary)
2. [Overview: What is the Live API & GenAI SDK?](#overview)
3. [Getting Started: Setting Up the SDK](#getting-started)
4. [Key Demos & Features](#key-demos--features)
   - [Gemini 2.0 Flash Model](#gemini-20-flash-model)
   - [Text-to-Text Generation](#text-to-text-generation)
   - [Text-to-Audio Generation](#text-to-audio-generation)
   - [Text-to-Audio Conversation](#text-to-audio-conversation)
   - [Function Calling](#function-calling)
   - [Code Execution](#code-execution)
   - [Google Search Integration](#google-search-integration)
   - [Audio Transcription](#audio-transcription)
   - [Voice Activity Detection (VAD)](#voice-activity-detection-vad)
   - [Gemini 2.5 Flash: Native Audio Dialog](#gemini-25-flash-native-audio-dialog)
5. [What's Next?](#whats-next)
6. [Personal Reflection](#personal-reflection)

---

## Event Summary

- **Event:** Google Developer Group IO Manila

- **Topic:** Introduction to MultiModal Live API & GenAI SDK

- **Speakers:** Ralph Vincent Regalado

- **Audience:** Developers, AI enthusiasts, and tech community members interested in the latest in generative AI and multimodal APIs.

The event provided a hands-on introduction to Google’s new Live API for Gemini, showcasing how developers can build real-time, interactive applications that process and generate text, audio, and even video using the GenAI SDK. The session was packed with live demos, practical code walkthroughs, and insightful discussions about the future of multimodal AI.

---

## Overview: What is the Live API & GenAI SDK?

- **Live API:** Enables low-latency, bidirectional voice and video interactions with Gemini, Google’s advanced generative AI model.
- **GenAI SDK:** A Python SDK that makes it easy to interact with Gemini models, supporting text, audio, and video input/output.
- **Why it matters:** These tools allow developers to create more natural, conversational, and interactive AI-powered applications, moving beyond just text to include voice and video.

> "The Live API is a game-changer for real-time, multimodal AI experiences." — Speaker

---

## Getting Started: Setting Up the SDK

**1. Install the SDK:**

```bash
pip install --upgrade google-genai
```

**2. Authenticate (for Colab):**

- If using Google Colab, authenticate your environment to access Google Cloud resources.

**3. Import Libraries:**

- Import necessary Python libraries, including `google.genai` and others for audio/text handling.

**4. Set Up Google Cloud Project:**

- Make sure you have a Google Cloud project with Vertex AI enabled.
- Set your `PROJECT_ID` and `LOCATION`.

**5. Create a Client:**

```python
from google import genai
client = genai.Client(vertexai=True, project=PROJECT_ID, location=LOCATION)
```

---

## Key Demos & Features

### Gemini 2.0 Flash Model

- The Live API is powered by the Gemini 2.0 Flash model, designed for fast, real-time interactions.
- Supports both text and audio modalities.

### Text-to-Text Generation

- **Demo:** Send a text prompt, receive a text response in real time.
- **Key Point:** Sessions are managed via WebSocket connections for low latency.

### Text-to-Audio Generation

- **Demo:** Send a text prompt, receive an audio response (choose from several AI voices).
- **Voices Available:** Aoede, Puck, Charon, Kore, Fenrir, Leda, Orus, Zephyr.
- **How:** Configure the `speech_config` to select the desired voice.

### Text-to-Audio Conversation

- **Demo:** Have a back-and-forth conversation with Gemini using text input and audio output.
- **Note:** Session context is maintained only during the active connection.

### Function Calling

- **Demo:** Define a Python function (e.g., get weather), describe it to the model, and let Gemini call it with arguments based on user prompts.
- **Key Insight:** All functions must be declared at session start; currently, only one tool is supported per session.

### Code Execution

- **Demo:** Ask Gemini to generate and execute Python code (e.g., calculate Fibonacci numbers, find palindromes).
- **How:** Register the code execution tool at session start.
- **Quote:** "You can now run code securely and get results instantly within your AI session."

### Google Search Integration

- **Demo:** Use the `google_search` tool to let Gemini fetch up-to-date information from the web (e.g., recent earthquakes).
- **Why it matters:** Enables the model to answer questions about recent events not in its training data.

### Audio Transcription

- **Demo:** Transcribe both input and output audio in real time.
- **Use Case:** Useful for accessibility and voice-driven applications.

### Voice Activity Detection (VAD)

- **What is it?** VAD detects when a user is speaking, allowing for natural interruptions and smoother conversations.
- **How:** Configure sensitivity and silence duration for optimal experience.
- **Key Point:** If the user pauses, the model can detect and handle interruptions gracefully.

### Gemini 2.5 Flash Native Audio Dialog

- **New Features:**
  - Enhanced voice quality and adaptability
  - Proactive audio (model only responds when relevant)
  - Affective dialog (model understands/responds to emotional tone)
- **Demo:** Showcased proactive and affective dialog capabilities for more natural, emotionally aware interactions.

---

## What's Next?

- Explore building web apps that use voice and camera with the Live API ([websocket demo app](https://github.com/GoogleCloudPlatform/generative-ai/tree/main/gemini/multimodal-live-api/websocket-demo-app)).
- Check out the [Live API reference docs](https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/multimodal-live).
- Dive into the [Google Gen AI SDK reference](https://googleapis.github.io/python-genai/).
- Browse more [notebooks and samples](https://github.com/GoogleCloudPlatform/generative-ai).

---

## Personal Reflection

Attending GDG IO Manila’s session on the MultiModal Live API and GenAI SDK was truly inspiring. The live demos made it clear how accessible and powerful these tools are for developers. I’m excited about the possibilities for building more interactive, human-like AI applications—especially those that can understand and respond to both voice and text in real time. If you’re interested in the future of AI, I highly recommend exploring these new capabilities!

---

_Copyright 2024 Google LLC. Licensed under the Apache License, Version 2.0._
