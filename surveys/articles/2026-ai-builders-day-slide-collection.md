**English** | [日本語](2026-ai-builders-day-slide-collection.ja.md)

# Agent decisions and memory corrections in the AI Builders Day 2026 slide collection

## Overview

Unable to attend AI Builders Day on December 19, 2026, @kuracchi_enj collected public presentations from X, Speaker Deck, connpass, and other sources in a [Qiita directory](https://qiita.com/kuracchi_enj/items/9b7d2a4de72d0a4e671b). Of the 22 decks listed when we checked, five appear in our [note on an attendee’s report](2026-jaws-ug-ai-builders-day.md). Six of the remaining 17 illustrate where agents make decisions and how to revisit those decisions when a premise turns out to be wrong.

## Six practical points

1. Measure speed, correct assignments, and total cost on the same requests. Across 42 support conversations, an LLM alone averaged 996 ms and routed 41 correctly. Applying fixed rules, then Strands Decider, then an LLM as needed averaged 257 ms and routed 40 correctly. Only eight requests reached the LLM. At published Tokyo rates, the estimated batch cost was $0.0323 for the first setup and $0.443–$0.876 including GPU costs for the second. [Routing experiment, slides 18–22](https://speakerdeck.com/shichijoyuhi/20261219-ai-builders-day-2026-decision-upload?slide=18)
2. Decide whose permissions each external API sees. In Iga’s example, a shared API key gives all callers the same downstream permissions even when Gateway identifies each user. For user-delegated OAuth, the return endpoint should verify that the person granting consent initiated the request. [OAuth, slides 9–13 and 21–29](https://speakerdeck.com/hironobuiga/20261219-ai-builders-day-agentcore-gateway-oauth?slide=9) · [AWS session binding](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/oauth2-authorization-url-session-binding.html)
3. When saving a decision, record which changes would trigger a review. With complete links, file search and graph traversal each found all seven affected records in both synthetic tasks. With one link removed, three of four graph-assisted responses stopped at six records. Each condition ran once. Include missing links in retrieval tests. [Graph memory, slides 10–15](https://speakerdeck.com/hbashimizu/aibuildersday-shimizu-graphmemory?slide=10)
4. Search memory for both the correction and the original error. Ten days after a family corrected a claim about meals at a class, their LINE agent stored a reminder to bring lunch supplies. A separate administrative agent looks for records derived from the error. The user can review what would remain, and Lambda deletes only approved records. [Long-term memory, slides 6–8 and 18–22](https://speakerdeck.com/yusukeshimizu/agentcore-memory-errors-that-persist?slide=19)
5. Check how the evaluation team created test errors. The internal chatbot team inserted one error into answers all four judges had accepted. Across 15 evaluators, the configuration using Opus 5.5 for five difficult, important criteria detected 87% of seeded errors. Production miss rates require separate measurement. [Strands Evals, slides 24–29](https://speakerdeck.com/andoooooo_bb/strands-evals-de-tsukuru-zensha-no-hinshitsu-kanri-kaizen-kiban?slide=27)
6. Log the decision to allow, deny, or stop a tool call before execution. Add response size and latency afterward. The SRE team at note enforces read-only access through credentials and tools. Its audit log preserves the reason for a stop while omitting argument values and response bodies. [SRE operations, slides 21–22](https://speakerdeck.com/shogo452/amazon-bedrock-agentcore-o-mochiita-sre-agent-no-kouchiku-to-unyou-1?slide=21)

## Finding the other 11 decks

- Runtime and controls — [Lambda and AgentCore](https://speakerdeck.com/gawa/ai-builders-day-2026-lambda-vs-agentcore) · [Zero trust](https://speakerdeck.com/kumaiu/jaws-ug-ai-buildersday-2026-ai-ejento-zero-torasuto-sekkei) · [Customizing Strands](https://www.docswell.com/s/3335137/K4N23W-jaws-ai-bld-day-2026) · [Amazon Connect](https://speakerdeck.com/shotashiratori/jaws-ug-20261219-hanesu-sekkei-no-gensoku)
- Business and development — [Business process redesign](https://speakerdeck.com/icoxfog417/ai-bpr-in-jaws-ug-ai-builder-day) · [AI-DLC failures](https://speakerdeck.com/kanamasa/ai-buidlerday-2026-ai-dlc-recap) · [Enterprise AI-DLC](https://speakerdeck.com/msoono/kigyou-de-ai-dlc-o-ya-te-mi-te-wakata-risou-to-genjitsu-v3) · [Teaching software development](https://speakerdeck.com/tomoki10/ai-native-sdlc-o-oshie-te-mi-te-kizuita-ai-jidai-no-kaihatsu-purosesu-no-kaekata) · [Kiro Crew](https://speakerdeck.com/licux/20261219-ai-builders-day)
- Physical tasks — [Poultry management](https://speakerdeck.com/tetutetu214/ai-builders-day-orenji-v31) · [Simulated drone control](https://speakerdeck.com/suzutatsu/slides)

## Sources and verification scope

- On December 20, 2026 JST, we checked the [directory](https://qiita.com/kuracchi_enj/items/9b7d2a4de72d0a4e671b) and the titles of the linked presentations. We counted 21 Speaker Deck links and one Docswell deck, excluding accompanying posts on X. The directory is updated over time and does not establish the total number of event sessions.
- For the six cases above, we read the relevant slide transcripts, checked routing counts against the image of slide 21, and compared the identity check with AWS documentation. The other 11 links are for navigation. We did not observe the talks, inspect underlying conversations, evaluation data, invoices, or production deployments, or reproduce the experiments.

[Theme index](README.md)
