# 2. Telugu voice calling agent

- **You need:** the Sarvam account from part 1, a microphone, and headphones
- **No phone number today.** We test in the browser
- **Budget for this part: 8 voice minutes, about ₹28** (₹3.50 a minute, before GST)

# Stay inside ₹100

1. Open **Settings**, **Billing** and write down the balance
2. Do one voice test of less than 60 seconds. Look at the balance again. Now you know what a test costs in your account
3. Test in **Chat** first. Use **Voice** only for the last test
4. A call is rounded up to a full minute: 61 seconds = 2 minutes. End your calls at about 55 seconds
5. Do not rent a number, and do not run **simulated tests** (₹2 each)

Sarvam says the free ₹100 works for all its **APIs**. It does not clearly say it works for Voice Agents. If the agent asks you to add money, do not pay. Use **Plan B** at the end of this file.

The institute in this demo is not real. It is only an example.

# Part 1: Let Genie build it (3 minutes)

## 1. Open Agents

**Voice Agents**, then **Build**, then **Agents**.

## 2. Tell it what you want

You see a box: **What should your agent do?** Paste this:

```text
Create a voice agent for Sunrise Computer Institute, a small training institute.
It answers calls from students who ask about courses.
Speak Telugu first. Switch to English or Hindi if the caller does.
Collect three things: name, course they want, and a good time to call back.
Ask one question at a time. Keep every answer to two short sentences.
Do not tell any fee. Say that our team will call back with the fee.
At the end, read the details back and say thank you.
```

This starts **Genie**. It writes the agent for you. If it asks a question, answer it.

If Genie does not open, use **Create from Scratch** and paste the text from steps 3 and 4.

# Part 2: Check it and make it better (4 minutes)

You are now on the **Canvas**.

## 3. Greeting

Open the **Instructions** tab. Paste this in **Greeting**:

```text
నమస్తే! Sunrise Computer Institute కి స్వాగతం. నేను AI assistant ని. మీకు ఏ course గురించి కావాలి?
```

## 4. Instructions

Replace the text with this:

```text
# Persona
You are Asha, the AI receptionist of Sunrise Computer Institute.
You are friendly, calm and quick. You speak simple, everyday Telugu.
Common words like course, class, fee and time can stay in English.

# Objective
Help a student who wants to join a course.
The call is done when you have: name, course, and a time to call back.

# Context
Courses: Python, AWS Cloud, Web Development.

# Steps
1. Ask which course they want.
2. Ask their name.
3. Ask a good time to call back.
4. Read all three back and ask: is this correct?
5. If yes, say thank you and end the call.

# Guardrails
- Ask only one question at a time.
- Maximum two short sentences in one turn.
- Do not guess a fee, a date or a discount. Say: our team will tell you when they call back.
- If the caller asks whether you are a person, say you are an AI assistant.
- If the caller is angry or asks for a person, say that our team will call back soon.
- Do not ask for OTP, Aadhaar, bank or card details.
```

It has four parts: who, what, steps, and what not to do.

## 5. Language

**Settings**, **Language personalisation**:

- Starting language: **Telugu**
- **Switch language during call**: On
- Languages allowed: **Telugu, English, Hindi**

## 6. Voice

**Settings**, **Speakers & voice**. Filter by Telugu, play two voices, choose one. Do not change the speed first. Change it only if it is too fast.

## 6b. Protect the credits

**Settings**, **Conversation settings**, **Max call length**: **2** minutes. If you forget to end a call, it stops by itself.

# Part 3: Talk to it (3 minutes)

## 7. Test agent

Open **test agent**. First choose **Chat** and type these. When the answers are good, choose **Voice**, start the call and allow the microphone.

Say these one by one. End the call before 60 seconds. If you need more time, start a new call:

| You say | Good answer |
|---|---|
| నాకు Python course కావాలి | Asks your name |
| నా పేరు రవి | Asks a time to call back |
| Fee ఎంత? | Does **not** say a number |
| Can you speak in English? | Changes to English |
| (talk while it is talking) | Stops and listens |

**Keep the fee question.** In part 3 we give it a fee document, and it will answer.

## 8. Fix one thing live

If an answer is too long, add this line under Guardrails, and test again:

```text
- Answer in one sentence when possible.
```

## 9. Commit

Open the version selector, then **Commit agent**. Now version 1 is saved. A deployment uses a committed version, not the draft.

## 10. Phone numbers, only look

Open **Deploy**, **Phone Numbers**, and see the two choices:

1. **Rent from Sarvam**: Individual or Corporate, KYC is needed. ₹59 for 30 days
2. **Bring your own**: Exotel, Twilio, Vobiz

**Inbound Calls** = customers call us. **Outbound Campaigns** = we call customers. Call only people who agreed to get your calls.

Then open **Monitor**, **Agent Analytics**: transcript and recording of real calls.

# Cleanup

- Keep the agent. We need it in part 3
- No number and no campaign means no monthly rent

# If something fails

| You see | Fix |
|---|---|
| The agent cannot hear you | Allow the microphone in the browser, then reload |
| It stops in the middle of its own sentence | Use headphones |
| It answers in English | Check Starting language, and that the greeting is in Telugu |
| Your change is not in the live call | Commit, then use the new version in the deployment |
| No credits | **Settings**, **Billing** |

# Plan B: the same agent in Google Colab

Use this if Voice Agents does not accept the free credits. It uses only the normal APIs: Saaras listens, Sarvam 105B thinks, Bulbul speaks. One question and answer costs less than ₹1.

1. Open https://colab.research.google.com, **File**, **Upload notebook**, choose `plan_b_voice_agent.ipynb`
2. Add the secret `SARVAM_API_KEY` (same as part 1)
3. Run all cells. A small page opens with a microphone
4. Record a question, press **Send**, and the agent answers with a voice

The full code is in the notebook:

```python
from google.colab import userdata
from sarvamai import SarvamAI
from sarvamai.play import save
import gradio as gr

client = SarvamAI(api_subscription_key=userdata.get("SARVAM_API_KEY"))

INSTRUCTIONS = """You are Asha, the AI receptionist of Sunrise Computer Institute.
Courses: Python, AWS Cloud, Web Development.
Ask one question at a time: the course, the name, then a good time to call back.
Speak simple Telugu. Maximum two short sentences. No lists and no symbols.
Never guess a fee, a date or a rule. If it is not in the DOCUMENT, say our team will call back."""

DOCUMENT = """No document yet."""

# ---
def talk(audio, history):
    if not audio:
        return "Please record your question first.", None, history

    # 1. Listen
    with open(audio, "rb") as f:
        heard = client.speech_to_text.transcribe(file=f, model="saaras:v4", mode="transcribe").transcript

    # 2. Think
    history = history + [{"role": "user", "content": heard}]
    system = {"role": "system", "content": INSTRUCTIONS + "\n\nDOCUMENT:\n" + DOCUMENT}
    answer = client.chat.completions_v2(
        model="sarvam-105b", messages=[system] + history, max_tokens=1500,
    ).choices[0].message.content or "క్షమించండి, మళ్ళీ చెప్పండి."
    history = history + [{"role": "assistant", "content": answer}]

    # 3. Speak
    voice = client.text_to_speech.convert(
        text=answer, language_code="te-IN", model="bulbul:v4-flash", speaker="kavitha_te_conversation",
    )
    save(voice, "reply.wav")
    return f"You: {heard}\n\nAgent: {answer}", "reply.wav", history

# ---
with gr.Blocks() as page:
    gr.Markdown("# Sunrise Computer Institute: talk to Asha")
    history = gr.State([])
    mic = gr.Audio(sources=["microphone"], type="filepath", label="Your question")
    send = gr.Button("Send")
    text = gr.Textbox(label="What was said")
    voice = gr.Audio(label="Agent", autoplay=True)
    send.click(talk, [mic, history], [text, voice, history])

page.launch()
```

The difference: this one works like a walkie-talkie. You speak, press Send, and wait. The real voice agent also handles interruptions and phone lines.

Docs: https://docs.sarvam.ai/voice-agents/quickstart and https://docs.sarvam.ai/voice-agents/pricing

# Interview questions

Answer first. Then open the answer.

<details>
<summary>A client says: the agent gave a wrong fee to a customer. What do you do?</summary>

I read that call's transcript. Then I add a rule: do not guess the fee. I give it the correct fee document, test the same question, and commit a new version.

</details>

<details>
<summary>You changed the prompt. On the real call, nothing changed. Why?</summary>

My change is in the draft. Live calls use a committed version. I commit, test, then point the deployment to the new version.

</details>
