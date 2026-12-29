# 1. Console tour, speak and listen

- **Cost:** a few rupees from the free Rs 100 credits
- **You need:** a Sarvam account and a Google account. Nothing to install, we use Google Colab

# Part 1: Console (6 minutes)

## 1. Log in

Open https://indus.sarvam.ai and sign up. The old link `dashboard.sarvam.ai` also comes here.

You see four products: **Voice Agents**, **Sarvam API**, **Content Studio**, **Cowork**. Open **Sarvam API**.

## 2. Credits

**Settings**, **Billing**: Rs 100 for a verified user. Credits do not expire.

Prices: https://docs.sarvam.ai/api/getting-started/pricing

| Work | Price before GST |
|---|---|
| Text to voice, Bulbul v4 Flash | Rs 2 for 1,000 characters |
| Voice to text, Saaras | Rs 0.49 a minute |
| Chat, Sarvam 105B | Rs 10 input, Rs 25 output, for 1 million tokens |

## 3. Chat playground and system prompt

Model **Sarvam 105B**. Ask without a system prompt:

```text
What is a load balancer?
```

Now add this system prompt, and ask the same question:

```text
You are a Telugu teacher for first-year students.
Answer in simple Telugu. Maximum 3 short sentences.
Give one example from daily life.
```

## 4. Bulbul playground

Model **Bulbul v4 Flash**, language **Telugu**. Play two or three voices:

```text
మీ EC2 instance ready గా ఉంది, please check చేయండి.
```

Change to **Bulbul v3** and hear the difference.

## 5. Saaras playground

Model **Saaras v4**. Record your voice in Telugu for 10 seconds. Try **transcribe** (Telugu) and **translate** (English).

## 6. API key

1. Open https://indus.sarvam.ai/key-management and create a key, name `demo`
2. Copy it now. The console shows it only one time

# Part 2: Code in Google Colab (4 minutes)

## 7. Open Colab and save the key

1. Open https://colab.research.google.com, **New notebook**. Or upload `speak_and_listen.ipynb`
2. Left side, **Secrets** (key icon), **Add new secret**
3. Name `SARVAM_API_KEY`, value: your key. Turn on **Notebook access**

The key is now hidden. It is not in the code.

## 8. Install

```python
!pip install -q -U sarvamai
```

```python
from google.colab import userdata
from sarvamai import SarvamAI
from sarvamai.play import save
from IPython.display import Audio

client = SarvamAI(api_subscription_key=userdata.get("SARVAM_API_KEY"))
print("Ready")
```

## 9. Speak

```python
voice = client.text_to_speech.convert(
    text="నమస్తే! V Cloud AI కి స్వాగతం. ఈ రోజు మనం Sarvam AI నేర్చుకుందాం.",
    language_code="te-IN",
    model="bulbul:v4-flash",  # without this line you get the older v3
    speaker="kavitha_te_conversation",
)
save(voice, "hello.wav")
Audio("hello.wav")
```

Press play. Change the text to your name and run it again.

More Telugu voices: `pooja_te_conversation`, `tarun_te_narration`, `kavitha_te_narration`

## 10. Listen

```python
for mode in ("transcribe", "translate"):  # Telugu text, then English
    with open("hello.wav", "rb") as f:
        result = client.speech_to_text.transcribe(file=f, model="saaras:v4", mode=mode)
    print(mode, ":", result.transcript)
```

First line: Telugu. Second line: English.

## 11. Cleanup

Console: **delete the `demo` key**.

# If something fails

| You see | Fix |
|---|---|
| `SecretNotFoundError` | The name must be exactly `SARVAM_API_KEY` |
| `NotebookAccessError` | Turn on **Notebook access** for the secret |
| 403 | The key is wrong or deleted |
| 402 | No credits left |
| 429 | Too many requests. Wait a little |
| The model or voice is not found | Names change. See https://docs.sarvam.ai/api/getting-started/models |
