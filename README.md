<p align="center">
  <img src="pocket-ledger-icon.png" width="110" alt="Pocket Ledger logo" />
</p>

<h1 align="center">Pocket Ledger</h1> <h4 align="center">Made by Aaditya Nilajagi</h4>
<p align="center"><b>Know where your money goes.</b> A pocket money and savings tracker built for how students in India actually spend.</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
  <img src="https://img.shields.io/badge/backend-none-blue" alt="No backend" />
  <img src="https://img.shields.io/badge/login-not%20needed-blue" alt="No login" />
  <img src="https://img.shields.io/badge/single%20file-index.html-orange" alt="Single file" />
  <img src="https://img.shields.io/badge/IAIB%202026-screening%20round-brightgreen" alt="IAIB 2026 screening round" />
</p>

<p align="center">
  <img src="pocket-ledger-phone-1-home.png" width="240" alt="Pocket Ledger home screen on a phone" />
</p>

---

## About this project

**Pocket Ledger is my named version of MoneyWise, Made by Aaditya Nilajagi.** It is my entry for the **IAIB 2026 by Upgrad School Of Tech(UGSOT)**, built for the problem statement **"MoneyWise: Pocket Money and Savings Tracker"**.

The problem statement asks for a browser-based tracker that helps students record pocket money received and money spent, understand their spending by category, and make progress towards a savings goal with a target date. It requires six features (F1 to F6), a dashboard with totals, a category chart and goal progress, and smart alerts such as "Save Rs 55 a day to reach your goal in 20 days." Pocket Ledger does all of this, plus the optional bonus ideas: a monthly budget, a no-spend streak, savings milestones and badges, and a money coach that uses the student's own data.

---

## The Problem: Pocket Money Disappears Without a Trace

Pocket money is often the first money a young person manages alone. It comes in small amounts, goes out in even smaller ones, and is gone before the month ends. Four things make this hard.

**1. Most young Indians were never taught how money works**
* In Standard & Poor's Global Financial Literacy Survey (2015), **76% of Indian adults** did not adequately understand key financial concepts. Only **14%** answered the risk diversification question correctly ([Business Standard](https://www.business-standard.com/article/pti-stories/76-indians-not-financially-literate-says-s-p-survey-115121500418_1.html)).
* The National Centre for Financial Education (NCFE) reports that **over 73% of India's adult population** fails to understand basic financial concepts ([Entrepreneur India, 2023](https://india.entrepreneur.com/news-and-trends/indias-unfinished-road-to-financial-inclusion/443430)).
* A 2022 field survey published in the RBI Bulletin found financial literacy was "relatively lower amongst the younger population". The **20 to 29 age group scored lowest** of all age groups ([RBI Bulletin, June 2023](https://www.rbi.org.in/Scripts/BS_ViewBulletin.aspx?Id=21865)).

**2. Spending has become small, frequent and invisible**
* UPI made up **85% of all payment volumes in India** in the first half of 2025 ([RBI Payment System Report, via Business Standard](https://www.business-standard.com/amp/finance/news/upi-accounts-for-85-of-payment-volumes-rbi-s-payment-system-report-125102301181_1.html)).
* As early as February 2022, **67% of UPI transactions were under Rs 500** ([NPCI data, via Inc42](https://inc42.com/buzz/67-of-upi-transaction-volume-was-under-inr-500-in-february-2022-npci-data)). Chai, a samosa or a bus ticket costs a few seconds and leaves no feeling of having spent.
* In a study of UPI users in which **51.6% of respondents were students**, **74.2%** said UPI had led them to spend more and **59.8%** said they had overspent because of it. One participant explained: "with UPI, it's just a number on the screen, and it doesn't feel the same way" ([From Cash to Cashless, arXiv 2024](https://arxiv.org/abs/2401.09937)).

**3. Pocket money arrives with no plan, and cash leaves no record**
* In a FamPay survey of **1,200 Indian teenagers** aged 10 to 19 (2020), only **23%** received regular pocket money, and about half got money whenever they asked their parents. **67%** still paid in cash ([Zee Business](https://zeebiz.com/personal-finance/news-tech-savvy-teens-still-prefer-cash-payment-survey-136721)).
* So a student's money is split between cash in the wallet and UPI on the phone, and no single place shows where it all went. Bank statements show only the UPI half, and never the reason.

**4. Saving rarely becomes a habit**
* According to the World Bank's Global Findex 2021, only **13% of Indian adults** saved at a financial institution in the past year, down from 20% in 2017 ([FinDev Gateway](https://www.findevgateway.org/blog/2022/11/what-findex-2021-tells-us-about-financial-inclusion-india)).
* A student saving for headphones usually has a target in mind but no idea how much to put aside each day, or whether this week's spending has pushed the goal further away.

**The gap.** Budgeting apps are built for salaried adults, with bank logins, credit cards and monthly salaries. A student with a few hundred or a few thousand rupees a month, in mixed cash and UPI, spending Rs 20 at a time, needs something much simpler: quick to log, honest about where the money went, and clear about what to do next. *The habit is easy to build. The right tool usually isn't there.*

---

## The Solution: How Pocket Ledger Solves Each Part

Pocket Ledger turns every rupee in or out into a quick entry, then answers the questions a student actually asks: where did my money go, how much can I spend today, and how much do I need to save each day to reach my goal?

| The problem | How Pocket Ledger answers it |
|-|-|
| **Small, invisible spends** (UPI under Rs 500, "just a number on the screen") | A quick entry for every spend: one-tap **Quick add** buttons for chai or a bus ticket, **entry templates**, and a **category guess** from the note ("samosa" becomes Food and Snacks). A **daily nudge** reminds the student to log the day. Logging takes seconds, so small spends stop disappearing. |
| **Cash and UPI in two places, with no single record** | One **history** of all money in and out, whatever the payment method, newest first, with **search and filters** by category and date. "This week" always means the last 7 days including today. |
| **No idea where the money goes** | A **dashboard** with total received, total spent and balance, a **spending-by-category chart**, a **last 7 days chart** and alerts such as "Food and Snacks are 45% of your spending." **Reports** add month over month, a spending calendar, biggest spends, weekend against weekday, needs and wants, and spending by mood. |
| **Overspending without noticing** | A **monthly budget** with a safe amount per day, **weekly category limits**, warnings after 3 days in a row on the same category, and **smart alerts** comparing this week with last week. They update on every change. |
| **Saving with no plan** | **Savings goals** with a name, target and date. The app shows exactly how much to save each day, with a **progress bar**, milestones at 25, 50, 75 and 100%, and a **goal timeline**. Round-up savings and a wishlist with price check help too. A **what-if slider** shows how much sooner a goal is reached by spending less. |
| **Low financial literacy** | An on-device **Money Coach** answers questions in plain words using the student's own numbers ("How much can I spend today?", "Where am I overspending?"), and gives tips such as "Is UPI safe?" and "How interest works". It is clearly labelled as simple rules, not an AI chatbot. |
| **Habits fade after a week** | A **no-spend streak**, **savings challenges** such as no snacks for 5 days, **badges and milestones**, and a **monthly money story** keep it rewarding without guilt. |
| **Privacy and access** | No login, no bank connection, no server and no cost. One `index.html` file that works on any phone or laptop browser, with data kept only on the device. |

**Example from the problem statement:** Kabir wants to save Rs 2,000 for headphones by 31 January. He logs his pocket money and his spends on snacks and travel. Pocket Ledger shows his balance, where his money goes by category and how far he has got, and tells him how much to save each day to reach his target.

---

## Try it

| | |
|-|-|
| **Live link, try it yourself** | https://aadityanilajagi00918.github.io/Pocket-Ledger |
| **Demo video** | https://youtu.be/cOF1ZCkpo1g |
| **Run locally** | See [Local setup](#local-setup) below |

The live link opens straight away, with no login, sign-up or password, on a phone or a laptop.

Tap **Load sample data** at the bottom of the page to explore a year of fictional entries.

<!--
TESTED WITH REAL PEOPLE (optional)
Only fill this in if you actually ran tests. Do not invent testers or quotes.
Example structure:
## Tested with real people
Pocket Ledger was used by N students aged X to Y on their own phones for Z days. This was informal testing.
**What we saw**
- ...
**What testers said** (paraphrased)
- ...
-->

---

## Screenshots

**Phone (360px wide)**

| Home | Spending by category | Smart alerts |
|-|-|-|
| <img src="pocket-ledger-phone-1-home.png" width="220" alt="Home with balance split" /> | <img src="pocket-ledger-phone-2-spending-chart.png" width="220" alt="Spending by category chart" /> | <img src="pocket-ledger-phone-3-smart-alerts.png" width="220" alt="Smart alerts" /> |

| Add entry with validation | History with search | Goals |
|-|-|-|
| <img src="pocket-ledger-phone-4-add-entry-validation.png" width="220" alt="Add entry form rejecting a negative amount" /> | <img src="pocket-ledger-phone-5-history-search.png" width="220" alt="History filtered by search" /> | <img src="pocket-ledger-phone-6-goals.png" width="220" alt="Goals and timeline" /> |

| Insights | Money Coach |
|-|-|
| <img src="pocket-ledger-phone-7-insights.png" width="220" alt="Insights overview" /> | <img src="pocket-ledger-phone-8-money-coach.png" width="220" alt="Money Coach answering a question" /> |

**Laptop**

| Dashboard | Smart alerts |
|-|-|
| <img src="pocket-ledger-laptop-1-dashboard.png" width="480" alt="Dashboard on a laptop" /> | <img src="pocket-ledger-laptop-2-smart-alerts.png" width="300" alt="Smart alerts card" /> |

| History | Goals |
|-|-|
| <img src="pocket-ledger-laptop-3-history.png" width="480" alt="History on a laptop" /> | <img src="pocket-ledger-laptop-4-goals.png" width="480" alt="Goals on a laptop" /> |

| Insights | Planner | Money Coach |
|-|-|-|
| <img src="pocket-ledger-laptop-5-insights.png" width="320" alt="Insights on a laptop" /> | <img src="pocket-ledger-laptop-6-planner.png" width="320" alt="Planner on a laptop" /> | <img src="pocket-ledger-laptop-7-money-coach.png" width="320" alt="Money Coach on a laptop" /> |

All screenshots use the built-in fictional sample data.

---

## How the six required features are met

| # | Feature | How Pocket Ledger meets it |
|-|-|-|
| F1 | Add entry with validation | Date, Money in or Money out, category, amount in rupees and an optional note. Blank, zero, negative, non-numeric and over-limit amounts are rejected, as are missing, impossible and future dates. Errors are explained in words under the field, never in a pop-up. Typing a note such as "samosa" suggests the category, and likely duplicates are flagged. |
| F2 | Saved history | Every entry, newest first, grouped by day. Saved in `localStorage`, so it survives a refresh or closing the browser. |
| F3 | Edit and delete | Edit or delete any entry. Totals, charts, goals and alerts update straight away. Deletes can be undone, and a Recent changes list steps back further. |
| F4 | Filter and search | Filter by type, category and date range, with quick chips for Today, This week (last 7 days including today) and This month. Search understands phrases like "food over 100 last week". Filters can be saved. |
| F5 | Goal and dashboard | Total received, total spent and balance, a spending-by-category chart (ring or bars), a last-7-days chart, and a goal progress bar with 25, 50, 75 and 100% milestones. Up to 5 goals. |
| F6 | Smart alerts | Worked out from your data on every change: daily amount to reach a goal (amount still needed divided by days left, rounded up), category share, this week against last week, no entries for 3 days, negative balance, budget nearly used or over, and goal due today, overdue or reached. |

**Categories.** Money out: Food and Snacks, Travel, Books and Stationery, Entertainment, Shopping, Other. Money in: Pocket Money, Gift, Other Income.

## Rules from the problem statement

| Rule | How Pocket Ledger follows it |
|-|-|
| Works on laptop and phone | Phone-first layout tested from 320px wide with no horizontal scrolling, 44px touch targets and 16px inputs. Laptop gets a wider grid. See the [screenshots](#screenshots). |
| No login or sign-up | None. Anyone with the link can use it. |
| Data saved in the browser | `localStorage`, key `pocketledger.v1`. Entries remain after refresh or reopening. No backend. |
| Sample or fictional data only | The built-in sample data is fictional, and the form reminds users not to enter real personal details. |
| List every AI tool, app builder, library and tool | See [Tools used](#tools-used). |
| No passwords, API keys or secrets | The code contains none and makes no network requests. |
| "This week" = last 7 days including today | Used everywhere: filters, charts, alerts and the coach. |

## Bonus features

* **Monthly budget**, with a safe amount per day, weeks under budget, and exam or holiday modes.
* **No-spend streak**, with your best streak and the last 7 days.
* **Badges and milestones**, with confetti in the app's own colours.
* **On-device Money Coach** with dozens of ready questions and a box to type your own. Follow-ups like "and last month?" work.
* **Emergency fund**, **subscriptions and auto-pay**, **recurring pocket money**, **lend and borrow**, **wishlist with price check**, **what-if slider**, **weekly category limits**, **round-up savings** and **savings challenges**.
* **Reports:** month over month, spending pace, monthly money story, savings rate score, category deep dive, weekend against weekday, spending calendar, biggest spends, needs and wants, spending by mood and year in review.
* **Money Statement** for 1 to 12 months, printable or saved as PDF.
* **Backup and restore** as JSON, export entries as CSV.
* **Keyboard shortcuts** on laptops and **accessibility settings** for larger text, stronger contrast and less motion.

---

## How the money is counted

The balance card splits your **total balance** (money received minus money spent) into three parts that always add up to it: **Money remaining**, **Saved for goals** and **Emergency fund**.

**Design choice: a goal counts only the money saved for it, not the whole balance.** The problem statement defines the saved amount as the current balance. That works for one goal, but Pocket Ledger supports up to 5 goals and an emergency fund. Counting the whole balance would show the same rupees as progress on every goal at once, including money already needed for this week's bus fare. So the student taps **Save for goal** to move money from Money remaining into a goal, and only that money counts towards its progress bar and daily target. Moving money between the three parts never changes the total balance.

* Money is stored as whole paise (integers), so there are no rounding errors.
* Dates are local `YYYY-MM-DD` strings compared day by day, so time zones cannot move an entry to the wrong day.
* "This week" always means the last 7 days including today. Nothing is hard-coded to a date or year.
* A built-in self-test checks the calculations: open the browser console and run `window.__pocketLedgerSelfTest()`.

---

## Architecture

```mermaid
flowchart TB
    subgraph Device["Your phone or laptop: nothing leaves this box"]
        HTML["index.html<br/>(HTML, CSS, JavaScript, inline SVG icons and charts)"]
        Logic["Calculations<br/>(totals, goals, alerts, budget, streaks)"]
        Coach["Money Coach<br/>(rule-based, runs in the page)"]
        UI["Screens<br/>Home, History, Goals, Planner, Insights, Coach"]
        LS[("localStorage<br/>key: pocketledger.v1")]
        File["Backup files<br/>(JSON and CSV, saved by you)"]

        HTML --> UI
        UI -- "add, edit, delete" --> Logic
        Logic -- "reads and writes" --> LS
        Logic --> Coach
        Coach -- "answers" --> UI
        UI -- "export and import" --> File
    end

    Internet(("Internet")) -.->|"no requests: no fonts, images, scripts or analytics"| Device
```

## Tech stack

| Layer | Choice | Why |
|-|-|-|
| UI | Vanilla HTML, CSS and JavaScript in one file | No build step, no dependencies, easy to audit |
| Charts and icons | Hand-written inline SVG | Works offline, no image or font downloads |
| Storage | `localStorage` (key `pocketledger.v1`) with a backup copy | Data stays on the device, no server needed |
| Money Coach | Rule-based matching on your own data | No API key, nothing sent anywhere, honest about what it is |
| Design | Flat, light fintech look, phone first | Readable at 320px wide, 44px touch targets, meaning never shown by colour alone |
| Hosting (demo) | GitHub Pages | Free, static, opens in seconds with no login |

## Tools used

As the problem statement asks, every tool used is listed here.

* **Claude (Anthropic):** AI assistant used to plan, write, test, edit & make the demo video and document the app.
* **Libraries and frameworks:** none. No CDNs, packages or external fonts.
* **GitHub and GitHub Pages:** code hosting and the live link.
* **Google Chrome with Playwright:** used to capture the screenshots in this README.
* **Gemini:** Used to create the logo of the app.
* **Voice Recorder:** recorded the voiceover for the demo video
* **Inter font:** (free under the SIL Open Font License) – used for the on-screen text in the demo video

<!-- Add any other tool you used, such as a video editor, a screen recorder, or the tool used to make the logo. -->

## Privacy

* No login, no account, no server, no analytics.
* All data is saved only in this browser, on this device. If storage is blocked, for example in some private windows, the app still works and shows a notice.
* No API keys or secrets in the code.
* All sample data is fictional. Please do not enter real personal details.
* Clearing your browser data deletes your entries, so use Backup now and then.

---

## Local setup

**Option 1: open the file**
Download or clone the repository and double-click `index.html`. It opens in any modern browser (Chrome, Edge, Firefox or Safari) on a laptop or phone.

```bash
git clone https://github.com/aadityanilajagi00918/Pocket-Ledger.git
cd Pocket-Ledger
```

**Option 2: run a local server**
If you prefer a local address:

```bash
python -m http.server 8080
```

Then open **`http://localhost:8080`** in your browser.

**Run the self-test**
Open the browser console and run:

```js
window.__pocketLedgerSelfTest()
```

## Project structure

All files sit at the root of the repository.

```
index.html                          The whole app
README.md                           This file
LICENSE                             MIT License
pocket-ledger-logo.png              Full logo with the Pocket Ledger name
pocket-ledger-icon.png              Logo icon, used at the top of this README and inside the app
pocket-ledger-phone-*.png           Phone screenshots (8)
pocket-ledger-laptop-*.png          Laptop screenshots (7)
```

## License

MIT, see [`LICENSE`](LICENSE).
