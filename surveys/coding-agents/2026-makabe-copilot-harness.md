**English** | [日本語](2026-makabe-copilot-harness.ja.md)

# What to remove from personal Copilot setups and what to check as a team

## Overview

In [his December 23, 2026 talk](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026), Toru Makabe distinguishes the harness built into a coding agent from the instructions and tools users add around it. He draws on customer engineering and internal development at Microsoft Japan.

### When personal skills get in the way

On [slide 12](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=12), Makabe describes a conflict between his personal azure-skills installation and team procedures. He removed neglected plugins and skills he could no longer explain. He prefers to distribute tools the team needs through its repository.

### What changed with built-in features

On [slides 13–14](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=13), Makabe reports using about one tenth as many AI credits per month after making Copilot Fusion the default as when he used a fixed frontier model. Quality was his personal judgment. Whether workloads matched is unclear. [GitHub bills each model used by Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) at its standard rate, and one task can involve several models.

Makabe reports over 90% automatic approval in his environment. According to [GitHub’s CLI guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview), Assisted uses a model to assess eligible requests while existing permissions and enterprise rules remain in force. Employer controls on devices and networks also informed his decision to reduce custom hooks.

### Where shared checks run

The team on [slides 18–19](https://speakerdeck.com/torumakabe/ghcp-harness-lookback2026?slide=18) works across operating systems and hardware, with costly Rust builds. Local adoption is optional. GitHub jobs check whether reported issues reproduce and whether tests cover changed behavior. One way to evaluate removing a customization is to borrow the held-out task approach from [RSIBench](2026-rsibench.md).

## Six practical steps

1. Repeat a task without personal settings.
2. Identify skills that conflict with shared procedures.
3. Document the purpose and review criteria for each retained setting.
4. Compare credits and rework per completed task of similar scope.
5. Track mistaken approvals separately from the automatic approval rate.
6. Try shared reproduction checks on historical bugs.

## Sources and scope

Added 2026-12-27 JST. Reviewed the public transcript of the 21-slide deck, especially slides 11–19, and the two GitHub guides. Billing records, approval logs and team CI results were unavailable.

[Topic index](README.md)
