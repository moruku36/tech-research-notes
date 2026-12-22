**English** | [日本語](2026-openai-gpt-6-2-cyber.ja.md)

# GPT-6.2 Cyber access and pre-release patch verification

## Overview

[OpenAI’s December 21 announcement](https://openai.com/index/introducing-gpt-6-2-cyber/) recommends checking the build customers receive alongside the source code. OpenAI reports that GPT-6.2 Cyber modified one router’s firmware directly and verified on the device that the original problem no longer reproduced. That test alone cannot establish that ordinary functions still work or that the fix applies to other devices.

### Daybreak access

At launch, only selected, vetted Red customers received GPT-6.2 Cyber access, including through Amazon Bedrock. All Red customers gained access to GPT-6.3 Astra with fewer refusals. Blue expanded invitations to test GPT-6 Astra and GPT-6.1 Sol. The earlier [Check Point note](2026-check-point-daybreak.md) covers a defensive use case.

### Organizational requirements

Under [section 5 of the system card](https://deploymentsafety.openai.com/gpt-6-2-cyber), organizations using this model through the OpenAI API must use IP allowlisting, workload identity federation or both. Some high-risk requests remain blocked even for approved users.

Standard retention applies by default. With limited approved exceptions, API customers using Zero Data Retention must use Private Safety Processing. Customers keep encrypted safety records in storage they control for at least 30 days. Automated checks run in a protected environment without exposing the underlying prompts or responses to OpenAI personnel.

## Six practical steps

1. Record the service tier and the models actually approved for use.
2. Confirm API access controls and assign responsibility for safety records.
3. Limit agent access to the files and network destinations needed for the work.
4. Match the release candidate to the device and version tested.
5. Record the original issue check separately from functional regression tests.
6. Define recovery steps and when to replace a temporary fix with a vendor release.

## Sources and scope

Added 2026-12-22 JST. Checked the announcement against the system card’s access and safeguards sections. OpenAI reported the device test. We did not run the model, repeat the test or inspect a customer deployment.

[Topic index](README.md)
