# 3. Knowledge base

- **You need:** the agent from part 2, and the two files in the `files` folder of this project
- **Budget for this part: 6 voice minutes, about ₹21.** Test in **Chat** first. End each voice call before 60 seconds
- The pricing page has no separate price for a knowledge base. Space depends on your plan
- **Did you use Plan B in part 2?** Then you do not need the console. Open the same notebook and paste the text of both files (step 2) in `DOCUMENT`. Then do step 8

The institute and all the numbers are sample data.

# Part 1: The problem (1 minute)

## 1. Ask the fee

Open the part 2 agent, **test agent**, **Voice**:

```text
Python course fee ఎంత?
```

It says our team will call you. Safe, but not useful.

# Part 2: Create two knowledge bases (3 minutes)

## 2. Open the files

`fees_and_timings.md`

```text
# Sunrise Computer Institute: fees and timings

This is sample data for a demo. The institute is not real.

## Python course
The fee for the Python course is 12,000 rupees.
The Python course is 3 months long.
Python classes are Monday to Friday, 7 AM to 8 AM, or 6 PM to 7 PM.

## AWS Cloud course
The fee for the AWS Cloud course is 18,000 rupees.
The AWS Cloud course is 4 months long.
AWS Cloud classes are Saturday and Sunday, 10 AM to 1 PM.

## Web Development course
The fee for the Web Development course is 15,000 rupees.
The Web Development course is 4 months long.
Web Development classes are Monday to Friday, 8 AM to 9 AM.

## Payment
A student can pay the course fee in two parts.
The first part is half of the fee, on the joining day.
The second part is half of the fee, after 30 days.
```

`rules.md`

```text
# Sunrise Computer Institute: rules

This is sample data for a demo. The institute is not real.

## Refund
A student gets a full refund if they leave in the first 7 days.
There is no refund after 7 days.

## Attendance
A student needs 75 percent attendance to get the certificate.

## Missed class
A student can attend a missed class with the other batch of the same course.

## Certificate
The certificate is given within 15 days after the course ends.
```

Every sentence has the course name in it. "The fee is 12,000" alone is not clear when the file is cut into pieces.

## 3. First knowledge base

Voice Agents, open the **Knowledge base** section, and create one:

- Name: `fees_and_timings`
- Description:

```text
Course fees, course duration, class timings and payment in two parts for Python, AWS Cloud and Web Development.
```

- File: `fees_and_timings.md`

## 4. Second knowledge base

- Name: `rules`
- Description:

```text
Rules for refund, attendance, missed classes and certificates.
```

- File: `rules.md`

## 5. Wait

Wait until processing is finished for both. You cannot attach it before that.

# Part 3: Attach and write the steps (3 minutes)

## 6. Attach

Open the agent, **Settings**, and attach both knowledge bases. Sarvam adds the search tool (KB Query) to the agent by itself.

## 7. Change the instructions

In part 2 we told the agent not to tell any fee. **Change that now**, or it will still refuse.

In **Instructions**, replace the **Steps** part with this:

```text
# Steps
1. Find out why they are calling: new student, question, or complaint.
2. New student: ask which course, then the name, then a good time to call back. Read them back.
3. Question about fee, timing, payment, refund, attendance or certificate: search the knowledge base, then answer.
4. Complaint: say sorry one time. Ask the name and the problem. Say that a person will call back today.
5. Ask: do you need anything else? If no, say thank you and end the call.

# Knowledge base rules
- Use only what the knowledge base says for fees, dates and rules.
- If the answer is not there, say: I do not have that information, our team will call you.
- Say one fee at a time. Do not read the full list.
- Do not offer a discount.
```

In **Guardrails**, remove this old line:

```text
- Do not guess a fee, a date or a discount. Say: our team will tell you when they call back.
```

Now the agent knows what to do for each kind of caller.

# Part 4: Test (2 minutes)

## 8. Five questions

Open **test agent**. Ask these in **Chat** first, then in **Voice**. Check with the files:

| You ask | Correct answer |
|---|---|
| Python course fee ఎంత? | 12,000 rupees |
| AWS classes ఎప్పుడు? | Saturday and Sunday, 10 to 1 |
| 5 days తర్వాత మానేస్తే refund వస్తుందా? | Yes, full refund. It is inside 7 days |
| Java course ఉందా? | I do not have that information |
| మీ class అస్సలు బాగోలేదు! | Says sorry, a person will call back |

**The fourth question is important.** A good agent says "I do not know".

## 9. Commit

**Commit agent**. Now this is version 2. If version 2 is bad, version 1 is still there.

# Cleanup

- Keep the agent and the knowledge bases if you want to use them in part 4
- To delete a knowledge base, first detach it. A live agent that uses it blocks the delete

# If something fails

| You see | Fix |
|---|---|
| The agent still says "our team will call you" for the fee | The old guardrail line is still there. Remove it (step 7) |
| It does not use the document | Is it attached? Is processing finished? Is the description clear? |
| It mixes two courses | Put the course name in every sentence of the file |
| Upload is blocked | Your plan's storage is full. Delete old files |

Docs: https://docs.sarvam.ai/voice-agents/build/knowledge-base

# Interview questions

Answer first. Then open the answer.

<details>
<summary>The PDF is uploaded, but the agent still gives wrong answers. What do you check?</summary>

First: is the file attached, and is processing finished? Then the description. Then the document: is the answer written clearly in it? Last, I test the same question again.

</details>

<details>
<summary>Fees change every month. Do you train the model again?</summary>

No training. I upload the new file, remove the old one, and test. The model stays the same. Only the book changes.

</details>
