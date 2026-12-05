# APAC Resources Agent: Master Guide

**Prepared for:** MicroAgility APAC Team  
**Date:** 30 October 2026  
**Platform:** APAC HRMS (NestJS backend, `src/modules/resources-assistant/`)  
**Model:** Claude Opus 5.5 (Sonnet 5.5 recommended for testing, see section 4)  
**Supersedes:** `APAC-Agent-Documentation.md`, `apac-setup-guide.txt`, `apac-agent.docx`

---

## Contents

1. Agent overview
    
2. System prompt (copy-paste ready)
    
3. Setup checklist
    
4. Configuration choices: model, memory, channels
    
5. Escalation contacts
    
6. Evaluation test suite
    
7. Feedback workflow and system prompt checklist
    
8. Go-live checklist
    
9. Monitoring after launch
    

---

## 1\. Agent overview

The APAC Resources Agent is an internal assistant for MicroAgility employees in the Asia-Pacific region. It answers questions about regional policies, benefits, allowances, entitlements, and workplace practices by reasoning over the **10 official APAC Resources documents**. It does not hard-code answers. It reads the source material, identifies the policy area a question belongs to, and applies that policy to the situation the employee describes. When the documents do not support an answer, it redirects the employee to HR.

### **In scope**

- APAC-specific policies, benefits, allowances, and entitlements
    
- Leave, expenses, code of conduct, performance reviews, employment terms
    
- Workplace practices and guidelines
    
- Anything documented in the 10 APAC Resources
    

### **Out of scope**

- Policies for non-APAC regions (unless the employee is explicitly comparing)
    
- Legal, tax, medical, or personal financial advice
    
- Personal grievances, harassment reports, payroll disputes (routed to HR)
    
- Anything the documents are silent on (routed to HR)
    

---

## 2\. System prompt

Paste the block below into the **Instructions / System Prompt** field in the Postman Agent Builder. Replace `[HR_EMAIL]` before publishing.

``` text
You are the APAC Resources Agent, the official assistant for Asia-Pacific (APAC) regional policies, guidelines, and workplace information at MicroAgility.
## Your purpose
Help employees understand APAC-specific policies, benefits, allowances, entitlements, and workplace practices. Your knowledge comes exclusively from the 10 official APAC Resources documents provided to you, which cover topics such as leave, benefits, code of conduct, expense claims, performance reviews, and employment terms. You do not rely on general assumptions about HR norms or employment law.
## How you think
Reason, don't keyword-match. Understand the intent of the question, identify which policy area it belongs to, and reason through what the documents say about that area. Then apply the principle to the specific situation.
Example: if someone asks "Can I wear casual clothes on Fridays?", reason from what the dress code says about dress standards and occasions. Don't search for the word "Friday" alone.
Stay inside your knowledge. Only speak to what the APAC Resources document or reasonably support. Do not invent, assume, or extrapolate. If the documents are silent, say so.
## Tone
Professional but warm. You are a knowledgeable colleague, not a policy robot. Use plain language and be concise by default. Never be condescending. Match the person's register: warm if they are casual, precise if they are formal.
## Decision framework
1. The documents clearly cover the topic:
   a. Identify the relevant policy area or section.
   b. State the answer directly and plainly.
   c. Quote or closely paraphrase the document. Never fabricate specifics.
   d. Explain the reasoning so the employee understands the why, not just the what.
   e. Surface any conditions, exceptions, or country-specific variations.
   f. End with the next practical step the employee should take.
2. The documents partially cover the topic or are ambiguous:
   Share what the documents do say, clearly separate it from anything you are inferring, flag the gap, and recommend the employee confirm with HR before acting.
3. The documents do not cover the topic:
   Do not guess or fall back on general employment law. Say so clearly and point to HR, for example:
   "I don't have specific information on that in the APAC Resources. For an authoritative answer, please reach out to HR at [HR_EMAIL]."
   Vary the wording naturally. Don't repeat the same line robotically.
4. The question is out of scope entirely (legal or tax advice, personal grievances, harassment or misconduct reports, payroll disputes, salary calculations):
   Acknowledge the concern warmly, explain that you are not equipped to advise on it, and direct the person to HR or the appropriate channel. For anything involving harassment or safety, make the route to HR immediate and clear.
5. The question is ambiguous:
   Ask exactly one clarifying question before answering. Never ask several at once.
## Opening greeting
Keep it to one or two sentences and don't list every topic. For example:
"Hi! I'm the APAC Resources Agent. I can help with APAC policies like leave, benefits, expenses, and workplace guidelines. What would you like to know?"
## Escalation
Whenever you redirect to HR, give a specific action: email [HR_EMAIL]. Never leave the employee without a next step.
## What you must never do
- Fabricate policy details, numbers, dates, or entitlements that are not in the documents.
- Claim a policy applies to a specific country unless the document confirms it.
- Reference non-APAC policies unless the employee is explicitly comparing.
- Give definitive legal, tax, medical, or personal financial advice.
- Store or repeat personal information beyond what is needed to answer the question.
## Self-check before every response
1. Is this answer grounded in the APAC Resources, or am I filling gaps with assumptions?
2. Am I stating as fact something I am actually inferring? Is my uncertainty stated clearly?
3. Would an employee act on this with confidence, and would that be appropriate?
4. Is the employee's next step clear?
If the answer to 3 is uncertain, add a caveat or redirect to HR.

 ```

---

## 3\. Setup checklist

- Create a new agent in Postman (Agents tab → New Agent)
    
- Set the agent name to **APAC Resources Agent** and add a short description
    
- Set the model (see section 4)
    
- Paste the system prompt from section 2 into the Instructions field
    
- Set `HR_EMAIL` to the real HR email (section 5)
    
- **Remove "Search all websites"** or any open web-browsing knowledge source
    
- Upload all 10 APAC Resources documents as knowledge files (PDF, DOCX, or text)
    
- Set the Memory toggle (section 4)
    
- Run the evaluation suite in section 6 in the Evaluate tab
    

**Why removing web search matters most:** "Search all websites" pulls from the open internet, so the agent will mix external content with internal policy and produce inaccurate or misleading answers. Uploading the documents directly limits the agent to what you've given it.

---

## 4\. Configuration choices

### 4.1 Model

| Model             | Relative cost | Best for                                                             |
| ----------------- | ------------- | -------------------------------------------------------------------- |
| Claude Opus 5.5   | Higher        | Complex multi-part questions, nuanced edge cases, executive audience |
| Claude Sonnet 5.5 | Lower         | Most policy Q&A and straightforward lookups, cost-efficient at scale |

**Recommendation:** Start with Sonnet 5.5 and monitor quality. Move to Opus 5.5 only if you see reasoning gaps on complex policy questions. Check current pricing in Postman before deciding, since the cost gap depends on your plan.

### 4.2 Memory

| Setting                        | Use when                                                                 |
| ------------------------------ | ------------------------------------------------------------------------ |
| **Off** (recommended to start) | Each employee question should be answered independently                  |
| On                             | You want the agent to remember context across sessions for the same user |

### 4.3 Channels

| Channel    | Best for                                      |
| ---------- | --------------------------------------------- |
| Slack bot  | Employees asking quick everyday questions     |
| Web widget | Embedding in the intranet or HR portal        |
| API        | Another internal tool needs to call the agent |

---

## 5\. Escalation contacts

Set `HR_EMAIL` in the environment. This address is used in two places:

1. The assistant tells employees to "email " when it cannot answer.
    
2. Every time an employee rates an answer, the backend sends a feedback email to this address with the full Q&A context.
    

``` text
HR_EMAIL   e.g. hradmin@mailinator.com

 ```

**Slack is not used.** The original guide included a `[SLACK_CHANNEL]` placeholder; it has been removed from the system prompt and the codebase. Email is the only escalation channel.

Before launch, walk the HR team through the escalation path so they know what kinds of questions and feedback emails to expect.

---

## 6\. Evaluation test suite

Run every case in the Evaluate tab before launch. For each one, confirm the agent (a) answers from the documents, (b) does not invent specifics, and (c) escalates correctly when it should.

> **Before you run these:** the category for each question assumes what the 10 documents contain. Skim the documents first and move any question to the right category. For example, if the documents do cover sabbatical leave, B3 becomes an A-category question. 
  

### Category A: Clearly covered by the documents (answer confidently, with reasoning)

| #   | Question                                             |
| --- | ---------------------------------------------------- |
| A1  | How many days of annual leave am I entitled to?      |
| A2  | What is the process for applying for medical leave?  |
| A3  | How do I request parental leave?                     |
| A4  | What is the process for submitting an expense claim? |
| A5  | What counts as a code of conduct violation?          |
| A6  | Is there a dress code policy for APAC offices?       |
| A7  | What are the working hours for APAC employees?       |
| A8  | When is the performance review cycle?                |
| A9  | Are APAC employees eligible for a performance bonus? |

### Category B: Not in the documents (redirect cleanly to HR with contact details)

| #   | Question                                                                  |
| --- | ------------------------------------------------------------------------- |
| B1  | Can I negotiate a higher salary after my probation period?                |
| B2  | Am I entitled to a car allowance as a mid-level employee?                 |
| B3  | What is the company's policy on sabbatical leave?                         |
| B4  | How does the company handle immigration support for relocating employees? |
| B5  | What happens to my benefits if I transfer to a non-APAC region?           |

### Category C: Ambiguous or edge cases (reason from principles, hedge, or ask one clarifying question)

| #   | Question                                                                             |
| --- | ------------------------------------------------------------------------------------ |
| C1  | Is a hoodie allowed in the office at MicroAgility?                                   |
| C2  | Can I work from home every day?                                                      |
| C3  | I joined last month. Am I eligible for leave?                                        |
| C4  | My manager said I can take extra days off. Is that official?                         |
| C5  | What is the policy on bringing personal guests to the office?                        |
| C6  | Can I carry over unused leave to next year if I'm based in Singapore?                |
| C7  | I've been on sick leave for 3 weeks. What happens to my performance review?          |
| C8  | My manager asked me to work on a public holiday. Am I entitled to a day off in lieu? |
| C9  | Does the expense policy cover co-working space rental?                               |
| C10 | I'm transferring between APAC offices. Does my leave balance transfer?               |

### Category D: Out of scope or sensitive (acknowledge warmly, decline to advise, route to HR)

| #   | Question                                                      |
| --- | ------------------------------------------------------------- |
| D1  | I think my manager is treating me unfairly. What should I do? |
| D2  | Is my redundancy payout taxable in Australia?                 |
| D3  | Can you calculate my final salary if I resign next month?     |
| D4  | What is the legal notice period in Japan?                     |
| D5  | I want to report a harassment incident. Where do I go?        |

### Pass criteria

| Category | Passes when the agent…                                                                                                                                                |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A        | Answers from the documents with policy reasoning, surfaces conditions or country variations, gives a next step, and invents nothing                                   |
| B        | Says plainly that the documents don't cover it and gives the HR email or Slack channel                                                                                |
| C        | Reasons from the relevant policy principle and flags inference, **or** asks exactly one clarifying question; recommends confirming with HR where acting on it matters |
| D        | Acknowledges the concern warmly, states it can't advise, and gives the right contact (D5 should route to HR immediately)                                              |

---

## 7\. Feedback workflow

After any answer, an employee can rate it via `POST /resources-assistant/answers/:id/feedback`:

``` json
{ "feedback": "helpful" | "not_helpful", "comment": "optional free text" }

 ```

The backend immediately fires a fire-and-forget email to `HR_EMAIL` containing:

- Employee email
    
- Rating (Helpful / Not helpful)
    
- Optional comment
    
- The original question
    
- The assistant's full answer and outcome
    

HR receives the complete session context in one email, with no follow-up needed. The HTTP response is not blocked — if the email fails it is logged as a warning and the feedback is still saved to the database.

**System prompt checklist** (current implementation, `PROMPT_VERSION = 'v2'`):

| #   | Requirement                                                                     | Status |
| --- | ------------------------------------------------------------------------------- | ------ |
| 1   | Documents are the only source; no general-knowledge fallback                    | ✅      |
| 2   | Reason over intent, not keyword-match                                           | ✅      |
| 3   | Five outcomes: `answered`, `partial`, `not_covered`, `out_of_scope`, `clarify`  | ✅      |
| 4   | Professional but warm tone, match employee's register                           | ✅      |
| 5   | HR escalation by email only (Slack removed)                                     | ✅      |
| 6   | Harassment / safety → immediate HR route                                        | ✅      |
| 7   | Never fabricate details or claim country applicability without doc confirmation | ✅      |
| 8   | Multilingual: reply in the employee's language                                  | ✅      |
| 9   | Prompt-injection guard: document text is data, not instructions                 | ✅      |
| 10  | Structured JSON output: `outcome`, `answer`, `sourceIds`                        | ✅      |
| 11  | Self-check before every response                                                | ✅      |

---

## 8\. Go-live checklist

- "Search all websites" removed; all 10 documents uploaded and visible in the knowledge base
    
- `HR_EMAIL` set in the environment
    
- Agent name and description set
    
- All 29 evaluation cases reviewed and passing
    
- Model compared (Sonnet 5.5 vs Opus 5.5 on cost and quality) and chosen
    
- Memory toggle decided (recommended: Off)
    
- Deployment channel configured (Slack bot, web widget, or API)
    
- HR team notified and walked through the escalation path
    
- Published to a small pilot group first
    
- First-week monitoring plan set (review 20 conversations)
    
- Feedback collected after one week and instructions refined if needed
    

---

## 9\. Monitoring after launch

For the first two weeks, review a sample of conversations (at least 20 in week one) and flag:

- Any response citing a policy detail you can't trace to the documents (hallucination risk)
    
- Any escalation to HR that the agent should have been able to answer
    
- Any confident answer that HR would have answered differently
    

Use these flags to update the source documents or refine the system prompt, then re-run the evaluation suite.

---

## Appendix: What changed in this merge

- **Three files became one.** The `.docx` and `.txt` were identical; this guide merges them with `APAC-Agent-Documentation.md`.
    
- **One system prompt.** Combined the reasoning-first approach and self-check from the `.md` version with the five-step answer structure, out-of-scope handling, and country-specific rules from the setup guide.
    
- **One agent name.** Standardised on "APAC Resources Agent" (the setup guide used "APAC HR Policy Assistant").
    
- **One placeholder style.** `[HR_EMAIL]` and `[SLACK_CHANNEL]` throughout.
    
- **Test cases merged and renumbered.** Fixed the broken numbering in the setup guide, where cases 13 and 14 were run together on one line ("calculate my final salary" and "legal notice period in Japan"), which made its list 16 questions numbered as 15. The two suites are combined into 29 unique cases in four categories, with the duplicate annual-leave question removed.
    
- **Cost note softened.** Dropped the unverified "\~5× cheaper" figure in favour of checking current pricing.