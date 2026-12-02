**Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.**

**NAME: PRIYANKA S**

**REGISTER NUMBER: 212224040255**

**DATE: 02/12/26**


**Prompt types covered:** Straightforward Prompts · Tabular Format Prompting · Preceding Question Prompting · Missing Word Prompting

## Aim

To write prompts for the four prompt types (Straightforward, Tabular Format, Preceding Question and Missing Word), apply them to an AI-powered customer support chatbot, compare the output of different AI tools, and evaluate the results using a rubric-based scoring method.

## Explanation

**Use case :** an AI-powered chatbot for an e-commerce company, *ShopEasy*, that helps customers with:

- Product troubleshooting
- Order tracking
- General inquiries (returns, warranty, payments)

The chatbot must handle varied queries efficiently while keeping a **conversational and user-friendly tone**.

### Prompt types explained

| Prompt Type | Meaning | When it helps | Example |
|---|---|---|---|
| **Straightforward** | A direct, clear instruction | Quick FAQs, short steps | "List three steps to fix a phone that will not charge." |
| **Tabular Format** | Output organised in rows and columns | Comparisons, multi-attribute info | "Compare Standard and Express delivery in a table." |
| **Preceding Question** | A guiding "why/what" question comes first so the model reasons before answering | Empathetic, explanatory replies | "Why do couriers delay parcels? Reassure the customer." |
| **Missing Word** | A template with blanks to be filled | Fixed policies, standard messages | "Returns are accepted within ____ days." |

---

## Procedure

> Outputs were generated with **Claude**. Prices, days and ticket numbers are sample values.

### 1. Straightforward Prompts

**Prompt 1.1:** `In two friendly sentences, tell a customer how to track their order using the Order ID.`

**Output:** Just open the **Track Order** page on our website and enter your Order ID with the email used at checkout. You'll instantly see where your parcel is and when it should arrive!

**Prompt 1.2:** `List three quick steps to fix a Bluetooth speaker that will not connect to a phone.`

**Output:**
1. Turn the speaker off and on, then put it in pairing mode (blinking light).
2. Delete the speaker from your phone's saved Bluetooth devices and pair again.
3. Charge the speaker fully, restart your phone, then reconnect.

### 2. Tabular Format Prompting

**Prompt 2.1:** `Create a customer-friendly table comparing Standard, Express and Same-Day delivery by delivery time, cost and tracking.`

**Output:**

| Delivery Option | Delivery Time | Cost | Tracking |
|---|---|---|---|
| Standard | 4-6 working days | Free above ₹499, else ₹50 | Yes |
| Express | 1-2 working days | ₹149 | Real-time |
| Same-Day | Within 12 hours (select cities) | ₹249 | Live courier tracking |

**Prompt 2.2:** `Give a table of three common laptop problems, their likely causes, and the first fix a customer should try.`

**Output:**

| Problem | Likely Cause | First Fix |
|---|---|---|
| Laptop will not turn on | Drained battery or faulty charger | Charge 30 min with the original charger, then hold the power button for 10 seconds |
| Slow performance | Too many startup apps or low storage | Close background apps and free up disk space |
| Wi-Fi not connecting | Router issue or disabled adapter | Restart the router and toggle Airplane mode |

### 3. Preceding Question Prompting

**Prompt 3.1:** `Why might a warranty claim be rejected? Then explain our 1-year manufacturing warranty and how to submit a replacement request, in a friendly tone.`

**Output:** Claims are usually rejected when the damage comes from drops, liquid exposure or repairs by unauthorised shops, since the warranty only covers manufacturing defects. If your product stopped working on its own within the first year, go to **My Orders > Request Warranty**, upload your invoice and a photo of the issue, and our team will reply within 24 hours!

**Prompt 3.2:** `What are common reasons a courier delays a parcel? Reassure the customer and explain what to do if it is more than 2 days late.`

**Output:** Delays often happen because of bad weather, heavy festive-season volume or rerouting at a regional hub, so please don't worry, your order is still on its way. If it is more than 2 days past the expected date, reply with your Order ID and we'll open a priority trace with the courier or arrange a replacement.

### 4. Missing Word Prompting

**Prompt 4.1:** `Complete the policy statement: "Customers can return or exchange an item within ____ days of delivery if it is unused and in its ____ packaging."`

**Output:** Customers can return or exchange an item within **7** days of delivery if it is unused and in its **original** packaging.

**Prompt 4.2:** `Fill in the blanks: "I understand how frustrating ____ can be. I have escalated your ticket (#____) to our senior team, who will contact you via ____ within 4 business hours."`

**Output:** I understand how frustrating **a delayed refund** can be. I have escalated your ticket (#**SE-7342**) to our senior team, who will contact you via **email** within 4 business hours.

---

## Comparison of AI Tools

> The Claude outputs above are real. The ChatGPT and Gemini column is a general qualitative assessment, not a fresh run of these exact prompts. For a strict comparison, run the same 8 prompts on each tool and re-score.

| Prompt Type | Claude | ChatGPT | Gemini |
|---|---|---|---|
| Straightforward | Concise, follows the "two sentences" limit closely | Concise and friendly, sometimes adds an extra line | Concise, sometimes adds extra tips or emojis |
| Tabular Format | Clean table, exact columns requested | Clean table, often adds a short intro or note | Clean table, sometimes adds extra columns |
| Preceding Question | Explains the cause, then gives warm, reassuring steps | Detailed and empathetic, tends to be longer | Detailed, often uses bullets and headings |
| Missing Word | Fills blanks accurately in one sentence | Fills blanks accurately, may add explanation | Fills blanks accurately, may offer alternatives |

---

## Evaluation

**Method:** Rubric-based scoring, each criterion from 1 (poor) to 5 (excellent).

| Criterion | What is checked |
|---|---|
| Accuracy | Is the information correct and relevant? |
| Clarity | Is it easy for a customer to understand? |
| Tone | Is it polite, friendly and conversational? |
| Format | Does it follow the requested format (two sentences, table, blanks filled)? |
| Completeness | Does it fully cover what was asked? |

### Scores by prompt type (Claude outputs)

| Prompt Type | Accuracy | Clarity | Tone | Format | Completeness | **Total /25** |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Straightforward | 5 | 5 | 4 | 5 | 4 | **23** |
| Tabular Format | 5 | 5 | 4 | 5 | 5 | **24** |
| Preceding Question | 5 | 4 | 5 | 4 | 5 | **23** |
| Missing Word | 5 | 5 | 4 | 5 | 3 | **22** |

### Scores by AI tool (estimated)

| AI Tool | Accuracy | Clarity | Tone | Format | Completeness | **Total /25** |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Claude | 5 | 5 | 5 | 5 | 4 | **24** |
| ChatGPT | 5 | 5 | 5 | 4 | 5 | **24** |
| Gemini | 4 | 4 | 4 | 4 | 5 | **21** |

**Evaluation summary**
- **Claude** follows format limits closely and keeps a warm, natural tone.
- **ChatGPT** is accurate and friendly, slightly more complete, but often adds text beyond what was asked.
- **Gemini** is thorough and organised, but tends to add unrequested content, which lowers format adherence.
- For a support chatbot all three are suitable; the choice depends on how strictly replies must follow a fixed format.

### Observations

- Straightforward prompts are fast and ideal for FAQs, but shallow.
- Tabular prompts are the easiest to scan, especially on mobile screens.
- Preceding question prompts give the most empathetic, reasoned replies.
- Missing word prompts give tight control over fixed policies, but answers are short.
- Policy values (days, prices, ticket IDs) are examples; a real chatbot must fetch them from company data.

---

## Conclusion

Prompt structure strongly affects the clarity, tone and reliability of chatbot answers. Straightforward prompts suit quick FAQs, tabular prompts suit comparisons, preceding question prompts suit empathetic explanations, and missing word prompts suit standard policies and escalation messages. Combining all four lets a support chatbot adapt its response format to each customer's need.

## Result

Thus, the various types of prompts (Straightforward, Tabular Format, Preceding Question and Missing Word) were executed successfully and the report was generated.
