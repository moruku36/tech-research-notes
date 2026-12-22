**English** | [日本語](2026-openai-chatgpt-financial-services.ja.md)

# Company screening and financial analysis evaluations in ChatGPT for Financial Services

## Overview

[OpenAI’s December 22 update](https://openai.com/index/chatgpt-financial-services-updates/) applies [GPT-6.3 Astra](2026-openai-gpt-6-3-astra-launch.md) to financial research. Company Screeners can filter public companies by revenue growth and operating margin. Analysts can then consult filings to separate acquisition effects from organic growth. A transcript link lets them replay an earnings call to check whether a shipping date was a commitment or an estimate. The announcement also describes comparing term sheets by email and sharing conversation history across Excel, Word and PowerPoint.

### Two evaluation designs

- **Supplied inputs.** OpenAI gave every model the information needed for 56 internal investment banking tasks. GPT-6.3 Astra averaged 50.9% versus 46.8% for Claude Fable 5.2, a 4.1 percentage point gap. OpenAI reported roughly 70% lower cost per task for Astra. These figures do not establish completion rates or department-wide savings.
- **Search index.** OpenAI held GPT-6.3 Astra fixed and compared the previous index with one that processes and summarizes financial documents ahead of queries. It reports higher scores with the new index at all five tested reasoning effort levels on both FrontierFinance and Vals AI’s Finance Agent v2.1.

### Data and access

The [plan guide](https://help.openai.com/en/articles/20001517-chatgpt-for-financial-services) lists LSEG I/B/E/S consensus estimates for nine metrics with five years of estimate history. Grata includes private company ownership and estimated revenue. Keep estimates distinct from reported figures. Nasdaq US equity quotes via FMP lag by at least 15 minutes and Daloopa financial data by 24 hours.

Standard Enterprise and Financial Services seats cannot share one workspace. The [setup guide](https://help.openai.com/en/articles/20001613-setting-up-and-using-chatgpt-for-financial-services) separates built-in data permissions from connections using existing firm subscriptions. At announcement, OpenAI was working with providers including S&P Global to support existing subscriptions through ChatGPT sign-in.

## Six practical steps

1. Align workspace boundaries with information barriers between teams.
2. Test known documents as an authorized user and record missing results.
3. Label each figure with its source, period, timestamp and status as actual, forecast or estimate.
4. Reconcile annual debt maturities with refinancing notes in subsequent quarterly filings.
5. Replay material statements to check qualifications and conditions.
6. Track retrieval and reasoning errors separately and include human review time in cost estimates.

## Sources and scope

Added 2026-12-23 JST. Checked the announcement and two official help articles. We did not repeat OpenAI’s evaluations, test a subscribed workspace or confirm eligibility for a particular Japanese firm. The [QD-Rec case](2026-buffett-code-qd-rec.md) separately examines diversity in acquisition rationales.

[Topic index](README.md)
