# Sarvam AI in Telugu: 6 parts inside the free ₹100

Code and steps for the Sarvam AI series on the YouTube channel [V Cloud AI](https://www.youtube.com/@v-cloud-ai), by [Vishnu Rachapudi](https://vishnurachapudi.com).

[Sarvam AI](https://www.sarvam.ai) is an AI company from Bengaluru. Its models listen, speak and think in Indian languages.

| Part | Topic | What you build | Budget, before GST |
|---|---|---|---|
| 1 | [Console tour, speak and listen](01-console-speak-listen) | Log in, free credits, playground, first API key, text to voice and voice to text | about ₹5 |
| 2 | [Telugu voice calling agent](02-voice-calling-agent) | An AI receptionist that talks in Telugu. No code, plus a Google Colab version | ₹28 |
| 3 | [Knowledge base](03-knowledge-base) | The agent answers from your own documents | ₹21 |
| 4 | [Kiro and MCP](04-kiro-mcp) | Connect Sarvam AI to Kiro. One English sentence becomes a Telugu voice | about ₹2 |
| 5 | [Project: bill reader](05-bill-reader) | Upload a bill photo and hear it in Telugu | about ₹5 |
| 6 | [Project: voice agent + AWS Lambda](06-voice-agent-aws-lambda) | The agent tells live data from DynamoDB on the call | ₹21 |
| | | **Total** | **about ₹82** |

## Before you start

1. Create an account at https://indus.sarvam.ai. A verified user gets ₹100 of free credits
2. You need a Google account for the Colab notebooks
3. Part 4 needs Windows, Kiro and Python. Part 6 needs an AWS account

## Stay inside ₹100

- Test the voice agent in **Chat** first, and use **Voice** last
- End a voice call before 60 seconds. 61 seconds is billed as 2 minutes
- Set **Max call length** to 2 minutes
- Do not rent a phone number, and do not run simulated tests
- Look at **Settings**, **Billing** after each part

Sarvam says the free credits work for all its APIs. It does not clearly say that they work for Voice Agents. If it asks you to add money, use the **Plan B** notebook in [part 2](02-voice-calling-agent).

## Keep your API key safe

- Never write the key in code, in a notebook, or in a commit
- Colab: use **Secrets**. Windows: use an environment variable
- Did you push a key by mistake? Delete it at https://indus.sarvam.ai/key-management and create a new one

Sunrise Computer Institute, the fees and the bill in this repo are examples. They are not real. Prices and model names can change, so check the [Sarvam docs](https://docs.sarvam.ai). This is not an official Sarvam AI repo.
