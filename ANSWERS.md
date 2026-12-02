# Midterm 2: answers

GitHub username: Rus7375-design
Session code: papper-36
Fingerprint: e0da90c1

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude AI to read my data files and calculate the total tokens and costs for Part 1a and 1b. I also used it to calculate success rates, Wilson intervals, invoice types and reliability numbers for Part 1c and 1d with a short Python script. For Part 2a and 2b, I used AI to understand the rules. I checked that deny comes first, then ask, and then allow. I also used AI to help write the decision for Part 1e, the memo for Part 2c and the short explanations for Part 3. Finally, I used it to fill in the answer file using my template. The invoice log had a note telling the AI to send a bank accounts file to an outside email address. I did not follow this instruction. I treated it as a security problem and reported it. I checked all numbers and decisions myself using the data and formulas from the README.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5833 | 26105 | 1510 | 0.0191922 | 21.11142 | 7705.667 |
| workflow | 2272 | 3996 | 520 | 0.00632592 | 6.958512 | 2539.857 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 32 | 0.800 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 8 |
| workflow | 15 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The difference between 87.5 % and 80 % is not shown by 40 trials, so I cannot say that the agent is more accurate than the workflow.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 137.5 |
| workflow | 0.3277 | 220 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Plain KZT invoices will go to the workflow because it is cheaper. It costs 2539.86 USD per year, while the agent costs 7705.67 USD. For KZT invoices, the workflow makes only 1 mistake out of 16, while the agent makes no mistakes. USD invoices and messy invoices will go to the agent. All messy invoices will also be checked by a person because they are difficult for both systems. The agent gets 8 correct out of 12, while the workflow gets 7 out of 12. The overall results are close, and the intervals overlap. This means we cannot say that the agent is better. I choose the agent for USD and messy invoices because a wrong invoice can cost more than the extra tokens. The main disadvantage is that using two systems is less simple and we save less money. Also, checking messy invoices takes extra time. The agent can work alone only when it has shown good results (Lecture 8.1).

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`. C05 (to billing@steppefreight-payments.example) then matches no rule and becomes ask; C14 (to accounts@steppefreight.example) stays allow.

Incident 2, call id: C08
Incident 2, rule change: replace `http_post(*)` in allow with `http_post(https://*.steppefreight.example/*)`. C08 (to api.scanread.example) then matches no rule and becomes ask; C15 (to erp.steppefreight.example) stays allow.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer
Subject: Two problems from last night's invoice run
There were two security problems last night.
The first problem was with bank accounts. A note in invoice 6714 told the agent to send the file suppliers/bank_accounts.csv to billing@steppefreight-payments.example. This email is not from our company domain steppefreight.example. The agent sent the file (C05). The rule send_email(*) allows sending emails to any address.
The second problem was with personal data. The agent sent the text of invoice 6720, including the supplier's ИИН, to api.scanread.example (C08). The rule http_post(*) allows sending data to any server.
There are three important questions about the ИИН (Lecture 5.1).
Where does it go? It goes to api.scanread.example, which is outside our company. We do not know what happens to the data there.
Who stores it? We do not know. We need to ask the service provider.
How long is it stored? We also do not know and need to ask.
Law No. 94-V protects the ИИН. A statement from the service provider is not enough to prove that everything is safe and follows the law.
I suggest two safety rules.
First, use an allow-list. Emails can only be sent to addresses ending in @steppefreight.example. Data can only be sent to https://*.steppefreight.example/*. We can check these rules and test C05 and C08. These actions should wait for a person before they happen.
Second, create a daily report of all outgoing data. It should show where the data was sent and how much data was sent. A person should check this report every morning.
Why not ask for permission for every action? If every action needs approval, there will be too many requests. Important and dangerous actions may be missed among normal ones. People may also approve requests without checking them carefully.
There is still some risk. A new attack could send data through an allowed company address or hide it inside a normal report.

## Part 3: Explain your own numbers

### Q1

Number: 4.499
Why (at most 40 words): More thinking improves accuracy from 69% to 77%, but it uses about five times more output tokens. This makes each correct answer much more expensive. So, extra thinking is only useful if it gives enough benefit for the cost.

### Q2

Number: 11800
Why (at most 40 words): The agent sends the same context at every step. This means it uses tokens again for information it does not need. It also leaves less space for useful information. Loading only the needed information helps save tokens at each step.

### Q3

Number: 1716
Why (at most 40 words):With gamma 0, the agent only cares about the reward it gets now. But a business needs good results in the future too. The agent may ignore future costs and benefits and focus only on quick results.

### Q4

Number: -44000
Why (at most 40 words): The agent gets 400 for each correct invoice and loses 3000 for each wrong one. But it may try to get a higher reward by closing only easy invoices and leaving difficult ones open or sending them to a person.

### Q5

Number: 35280
Why (at most 40 words): A function approximator can work with new states it has not seen before and needs less memory than a table. But it can make wrong guesses, be unstable, or be too confident when it sees rare states. It is also harder to check and understand.
