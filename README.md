# Build an AI Chatbot with Amazon Bedrock

A hands-on project demonstrating how to build an AI chatbot using Amazon Bedrock and the Claude model family. Three progressively more advanced implementations are included, from a basic chat client to a production-ready version with guardrails.

---

## Project Structure

| File | Description |
|---|---|
| `bedrock_chat.py` | Basic chatbot with no memory or context. Each message is independent. |
| `bedrock_chat_revised.py` | Improved version with conversation history and system context. The model remembers prior turns in the session. |
| `bedrock_chat_guardrail.py` | Guardrail-enabled version that enforces content and topic restrictions using Amazon Bedrock Guardrails. |

---

## Prerequisites

- Python 3.8 or higher
- An AWS account with Amazon Bedrock access
- AWS credentials configured locally (`aws configure` or environment variables)
- Model access enabled for Claude in the Amazon Bedrock console

### Install dependencies

```bash
pip install boto3
```

---

## Setup

### 1. Enable model access

Go to the Amazon Bedrock console, navigate to **Model access**, and request access to the Claude model you intend to use (for example, `anthropic.claude-3-sonnet-20240229-v1:0`).

### 2. Configure AWS credentials

```bash
aws configure
```

Provide your AWS Access Key ID, Secret Access Key, and preferred region (for example, `us-east-1`).

---

## Usage

### Basic chatbot (no memory)

Each user message is sent independently. The model has no knowledge of previous messages.

```bash
python bedrock_chat.py
```

### Revised chatbot (with conversation history)

The full conversation history is passed with each request, so the model maintains context across turns.

```bash
python bedrock_chat_revised.py
```

### Guardrail-enabled chatbot

Applies an Amazon Bedrock Guardrail to filter and restrict model inputs and outputs according to defined policies.

```bash
python bedrock_chat_guardrail.py
```

---

## Creating a Guardrail on Amazon Bedrock

1. Open the **Amazon Bedrock** console and select **Guardrails** from the left sidebar.
2. Click **Create guardrail** and give it a name and optional description.
3. Configure the policies you want to enforce:
   - **Content filters** -- block harmful, hateful, or explicit content by severity level.
   - **Denied topics** -- define topics the model should refuse to discuss (for example, competitor products, legal advice).
   - **Word filters** -- block specific words or phrases.
   - **Sensitive information redaction** -- detect and mask PII such as names, emails, or phone numbers.
4. Set the **blocked messaging** responses that users will see when a guardrail is triggered.
5. Click **Create guardrail**. Note the **Guardrail ID** shown on the detail page.
6. Create a **version** of the guardrail by clicking **Create version** on the guardrail detail page.
7. Copy the Guardrail ID and version into `bedrock_chat_guardrail.py` where the variables are defined.

---

## Configuration

Inside each file, update the following variables to match your setup:

```python
MODEL_ID = "anthropic.claude-3-sonnet-20240229-v1:0"  # Your chosen model
REGION   = "us-east-1"                                 # Your AWS region

# Only in bedrock_chat_guardrail.py
GUARDRAIL_ID      = "your-guardrail-id"
GUARDRAIL_VERSION = "1"
```

---

## How Each Version Differs

**bedrock_chat.py**
- Sends a single message per API call
- No system prompt
- No conversation memory

**bedrock_chat_revised.py**
- Maintains a messages list that grows with each turn
- Passes a system prompt to set the assistant behavior and context
- Suitable for multi-turn conversations

**bedrock_chat_guardrail.py**
- Builds on the revised version
- Attaches a guardrail ID and version to every API call via `guardrailConfig`
- Blocked inputs and outputs return a configured fallback message instead of model output

---

## Resources

- [Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [Boto3 Bedrock Runtime Reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-runtime.html)
- [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
- [Supported Claude Models on Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html)
