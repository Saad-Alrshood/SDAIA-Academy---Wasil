# SDAIA-Academy---Wasil
Wasil is a digital assistant for the fictional Darb Public Transport Authority, providing Arabic and English support for trip inquiries, fare and refund policies, and complaint registration using synthetic data.
# Wasil – AI-Powered Public Transport Passenger Assistant

## Project Overview

Wasil is a bilingual AI-powered passenger assistant developed as an educational project for the SDAIA Academy AE-203 course, *Building AI Agent Systems*.

The project simulates a digital customer service assistant for **Darb Transit Authority**, a fictional public transport authority. It helps passengers in both Arabic and English by answering trip-related questions, retrieving information from transport policies, and creating complaint tickets in a simulated environment.

Wasil is designed to handle passenger requests through a combination of language understanding, tool calling, and retrieval-augmented generation (RAG).

## Problem Statement

Public transport inquiries may involve multiple tasks within a single message. For example, a passenger may ask about a delayed trip, whether they are eligible for a refund, and how to submit a complaint.

Handling such requests requires the assistant to:
- Identify the relevant trip and verify its status.
- Retrieve the applicable fare or refund policy.
- Create a complaint ticket when requested and when sufficient information is available.
- Ask for clarification or abstain when the available information is insufficient.

Wasil brings these tasks together into one assistant workflow.

## Key Features

- **Bilingual Support:** Understands and responds to passenger inquiries in Arabic and English.
- **Trip Status Lookup:** Uses the `get_trip_status` tool to retrieve trip information.
- **Policy Information Retrieval:** Uses RAG to search policy documents and provide answers supported by source references.
- **Complaint Registration:** Uses the `create_ticket` tool to create simulated complaint tickets and return a ticket reference when successful.
- **Structured Information Extraction:** Extracts relevant details such as route, date, complaint type, and refund requests.
- **Controlled Agent Execution:** Applies a configurable maximum number of agent steps.
- **Abstention and Clarification:** Requests missing information or declines to answer when evidence is insufficient.
- **Safety Controls:** Tests handling of synthetic personal information, malicious instructions, and out-of-scope requests.

## How It Works

Wasil follows a structured workflow:

1. Receives a passenger message in Arabic or English.
2. Identifies the passenger's intent and extracts relevant information.
3. Validates the extracted information before executing an action.
4. Calls the appropriate tool to check trip status or register a complaint.
5. Retrieves relevant policy passages when answering policy-related questions.
6. Generates a response based on verified tool results and retrieved documents.
7. Abstains or requests clarification when the available evidence is insufficient.

## Technology and Concepts

- Python
- AI Agents and Tool Calling
- Retrieval-Augmented Generation (RAG)
- FastAPI
- Structured Data Extraction and Validation
- Agent Workflow Evaluation
- Safety and Input/Output Validation
- Git and GitHub
- Google Colab

## Evaluation and Testing

The project includes a reference evaluation set of at least 40 cases covering:

- Passenger information extraction.
- Tool execution and error handling.
- Policy-based answers and source citations.
- Abstention when sufficient evidence is unavailable.
- Safety and input validation.

The evaluation process also examines agent execution limits, response quality, and the impact of configuration changes.

## Project Scope and Limitations

Wasil is an educational prototype built using fully synthetic data for the fictional Darb Transit Authority.

The project operates in a simulated environment without requiring a live model provider API key. Trip information and complaint registration are simulated.

It does not process actual refunds, connect to real transport ticketing systems, or provide a production service to the public.

Further validation, integration with real data sources, security reviews, and operational approvals would be required before any real-world deployment.

## Training Program

Developed as part of the **SDAIA Academy AE-203 – Building AI Agent Systems** training program.

### References

- [SDAIA Academy – GitHub](https://github.com/SDAIAAcademy)
- [AE-203 Course Repository](https://github.com/SDAIAAcademy/ae-203)
- [AE-203 Course Website](https://sdaiaacademy.github.io/ae-203)

