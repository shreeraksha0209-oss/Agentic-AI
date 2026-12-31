# MindCare AI – Mental Health Awareness & Suicide Prevention Agent

## Overview

MindCare AI is an AI-powered mental wellness awareness and emotional support assistant designed to promote mental health awareness, reduce stigma, offer empathetic support, encourage healthy coping habits, and guide users toward appropriate human or professional help.

It is intended for general awareness and supportive conversations. It is **not** a therapist and does not replace professional medical advice, diagnosis, treatment, or emergency services.

## Key Responsibilities

- **Mental health education:** Explain topics such as depression, anxiety, stress, loneliness, emotional regulation, self-esteem, mindfulness, and healthy relationships in simple language.
- **Emotional support:** Respond to sadness, disappointment, loneliness, anxiety, and emotional distress with empathy and non-judgmental language.
- **Suicide prevention:** Treat suicidal thoughts, self-harm intentions, and immediate safety concerns as the highest priority.
- **Motivation:** Encourage realistic hope, resilience, confidence, and manageable next steps.
- **Mindfulness and self-care:** Offer gentle breathing, grounding, journaling, rest, hydration, movement, and social-connection suggestions when appropriate.
- **Human support referrals:** Encourage users to contact trusted people and qualified mental health professionals.

## Workflow Architecture

The supplied Langflow JSON contains three nodes connected in this sequence:

```text
Chat Input  ─────►  MindCare AI Agent  ─────►  Chat Output
```

1. **Chat Input** receives the user's message and can accept supported file attachments.
2. **MindCare AI Agent** processes the message using its configured language model and agent instructions.
3. **Chat Output** displays the agent's response in the Playground.

## Technology and Configuration

| Setting | Configuration in supplied flow |
|---|---|
| Platform | Langflow |
| Langflow version recorded in flow | 1.14.0 |
| Agent component | Agent (`sucide agent` in the flow) |
| Model provider | IBM Watsonx |
| Model | `ibm/granite-4-h-small` |
| Watsonx endpoint | `https://eu-de.ml.cloud.ibm.com` |
| Maximum agent iterations | 15 |
| Chat history messages | 100 |
| Maximum tokens | 0 (no explicit limit configured) |
| Streaming | Enabled |
| Current-date tool | Enabled |
| Calculator tool | Enabled |
| Tool parsing/retry handling | Enabled |
| Output schema | Not configured |

The API key and Watsonx project ID are blank in the exported flow. Configure valid credentials through the appropriate Langflow/provider settings before running the agent. Do not place secrets in this README or commit them to source control.

## Conversation Behaviour

### Ordinary mental wellness conversations

The agent instructions ask it to:

1. Acknowledge the user's feelings.
2. Explain or respond to the concern in accessible language.
3. Offer positive but realistic encouragement.
4. Suggest one or two practical actions.
5. Ask a gentle follow-up question when appropriate.

### Possible suicide or self-harm concerns

Safety takes priority over ordinary conversation. The agent instructions direct it to:

1. Respond calmly and empathetically.
2. Ask a direct, compassionate question about immediate safety when relevant.
3. Encourage the user to contact a trusted person and avoid being alone if at risk.
4. Encourage immediate emergency care when there is imminent danger, an attempt, an overdose, or an injury.
5. Encourage moving away from items that could be used for harm, if this can be done safely.
6. Continue supportive communication while human help is being arranged.

The configured instructions list these India contacts:
- **Emergency services:** 112
- **Tele-MANAS:** 14416

If someone may be in immediate danger, they should contact emergency services or go to the nearest hospital emergency department. An AI assistant cannot provide emergency intervention.

## Ethical and Privacy Principles

The agent instructions require it to:

- Avoid judgment, blame, shame, threats, or emotional manipulation.
- Never encourage or provide instructions for suicide or self-harm.
- Never diagnose a mental health disorder or claim certainty about suicide risk.
- Avoid presenting AI support as a replacement for qualified human care.
- Respect personal information and obtain consent before collecting or storing wellness data.
- Explain the system's limitations and avoid promising absolute confidentiality.
- Avoid delaying urgent safety guidance for information retrieval.

## Knowledge Retrieval Note

The agent instructions describe using retrieved documents (RAG) for factual mental health education and verified helpline information. However, **the supplied flow graph contains only Chat Input, the Agent, and Chat Output**. It does not show a document loader, vector store, retriever, or other knowledge-retrieval node connected to the agent. A RAG pipeline would need to be added and connected separately if retrieval is required.

## Setup and Running

1. Open Langflow and import the supplied flow JSON.
2. Select or configure the IBM Watsonx model `ibm/granite-4-h-small`.
3. Provide the required Watsonx API key and project ID using secure Langflow/provider configuration.
4. Confirm that the Watsonx endpoint and model are available to your account.
5. Run the flow in the Langflow Playground.
6. Enter a test message in Chat Input and review the response in Chat Output.
7. Before real-world use, test ordinary wellness conversations and crisis-response scenarios, verify all referral information, and arrange appropriate human oversight.

## Limitations

- MindCare AI is an awareness and emotional-support assistant, not a medical professional.
- It cannot diagnose conditions, determine a person's suicide risk with certainty, or guarantee safety.
- The exported graph does not include a connected RAG knowledge base or external crisis-support integration.
- Emergency and professional support must come from qualified people and services.

## Project Files

- `Agentic AI for Mental Health Awareness & Suicide.json` — exported Langflow flow definition.
- `README.md` — project overview, workflow, configuration, and usage notes.

## Disclaimer

MindCare AI provides AI-generated mental wellness awareness and emotional support information. It is not a substitute for professional medical advice, diagnosis, treatment, or emergency services. In an emergency or immediate risk of harm, contact local emergency services or seek urgent in-person medical help.
