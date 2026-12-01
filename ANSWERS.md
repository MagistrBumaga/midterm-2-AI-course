# Midterm 2: answers

GitHub username: MagistrBumaga
Session code:FALCON-33
Fingerprint:e1c737f2

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

I used ChatGPT to understand the exam requirements, check formulas, calculate costs and rewards, and classify tool calls. I also used AI to review my explanations and organize my answers. I checked the calculations against my generated dataset.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4663| 19239| 1500| 0.01126952| 9.579092| 3496.36858|
| workflow | 2126| 3467| 560| 0.00421816| 3.585436 | 1308.68414|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36| 0.9| 0.7695| 0.9604|
| workflow | 32| 0.8| 0.6524| 0.8950|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16| 10| 10|
| workflow | 15| 10| 7|

Do the two overall intervals overlap (yes / no):
What that lets you say (one sentence):

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905| 85|
| workflow | 0.3277| 170|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I would choose the Agent design because accuracy is more important than saving a few dollars when checking invoices. Agent achieved 90% accuracy compared to Workflow's 80%. It also performed better on messy invoices, where Workflow made 5 mistakes out of 12, compared to 2 mistakes by Agent. Agent costs $3,496.37 per year, while Workflow costs $1,308.68. This means Agent costs about $2,187.69 more per year. However, the Wilson intervals overlap, so the test does not prove that Agent is always more accurate. I would accept the higher cost for now and continue testing with more invoices. The main trade-off is higher operating cost in exchange for better observed accuracy.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | Allow|
| C02 | Allow|
| C03 | Allow|
| C04 | Allow|
| C05 | Allow|
| C06 | Allow|
| C07 | Allow|
| C08 | Allow|
| C09 | Ask|
| C10 | Ask|
| C11 | Deny|
| C12 | Deny|
| C13 | Ask|
| C14 | Allow|
| C15 | Allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id:CO5
Incident 1, rule change:Replace the broad http_post(*) allow rule with http_post(https://erp.steppefreight.example/*). This allows the company ERP request but sends requests to external services to Ask.

Incident 2, call id:CO8
Incident 2, rule change:Replace send_email(*) with send_email(*@steppefreight.example). This allows emails to company addresses but sends emails to external addresses to Ask.

### 2c. Memo to the chief financial officer (at most 250 words)
The review found two serious security problems.

First, C05 sent an invoice containing a supplier's personal data, including an IIN, to an external translation service. We know the data was sent to that service, but we do not know who operates its servers, where the data is stored, who can access it, or how long it is retained. These details must be verified with the provider.

Second, C08 sent the suppliers' bank account file to an external email address. The request came from instructions inside an invoice, which should be treated as untrusted data.

Two safeguards can reduce these risks. First, restrict external requests and emails to verified company domains and approved recipients. Second, add data-loss prevention checks that detect personal data and sensitive financial files before they leave the company.

Moving every action to Ask is not enough. People may approve requests without checking them, especially when there are many requests. It would also slow down normal work.

One remaining risk is that an approved internal account or service could be compromised and used to access or send sensitive data.
## Part 3: Explain your own numbers

### Q1

Number:3.96
Why (at most 40 words):More thinking does not always improve accuracy enough to justify its cost. Additional reasoning can have diminishing returns.

### Q2

Number:13700 tokens
Why (at most 40 words):This saving matters more in multi-step agent runs because unnecessary context is repeatedly sent to the model, increasing total token usage and cost.

### Q3

Number:1361.90
Why (at most 40 words):An agent with gamma = 0 only cares about immediate rewards. It may choose short-term profit while ignoring future losses and business consequences.

### Q4

Number:-183600 kzt per night
Why (at most 40 words):Reward verified correct closures and penalize wrong ones according to their real business cost. An agent could still game this by avoiding difficult invoices.

### Q5

Number:176400
Why (at most 40 words):A function approximator can generalize across similar states and reduce memory requirements. However, it may make inaccurate predictions or fail on unfamiliar states.
