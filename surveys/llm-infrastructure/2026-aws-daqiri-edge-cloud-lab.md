**English** | [日本語](2026-aws-daqiri-edge-cloud-lab.ja.md)

# AWS and NVIDIA DAQIRI: what the edge-to-cloud lab demo measured

## Overview

- In the prototype, NVIDIA DAQIRI handles acquisition and a classifier on the DGX Spark triages incoming data. Escalations are stored on AWS and assessed by a model on Amazon Bedrock. An EC2 GPU retrains the edge classifier, and the edge checks the published model’s checksum before applying it. The experiment uses a simulated instrument and a static Instrument Registry snapshot. Commands to instruments and coordination across instruments are future work. [AWS article](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/) · [Sample README](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md)
- In the November 16 run on DGX Spark and a `g5.xlarge` in Oregon, each pass used 1,280 synthetic spectra grouped into 40 windows. The edge escalated 10 windows on the first pass and zero after the model update on the same stream. The logs report 18.825 seconds for the ten sequential Claude Sonnet 5.5 verdicts and 2.391 seconds for A10G retraining. The roughly 21-second figure covers those two stages. Model pull time was unmeasured. A separate synthetic evaluation drew new samples from the same emulator, while performance on held-out real instrument data remains unverified. [Recorded run](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/tree/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/demo_1794883983) · [Sample README](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md)
- The roughly 200 Gb/s figure is from a separate two-link cabled loopback on one DGX Spark. Over a 30-second test with 8,000-byte payloads, the authors report 201.7 Gb/s on the wire, 199.2 Gb/s delivered to the application, and matching transmit and receive counters for about 92.7 million packets. In a 15-second-per-point edge-only synthetic sweep, the optimized CNN path handled up to 1.5 Gb/s with no windows lost. Neither throughput test includes cloud processing. [AWS loopback log](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/spark/wire_loopback/20261106T194324Z-dual-link/SUMMARY.txt) · [Edge sweep](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md#our-edge-pipeline-over-the-same-cable) · [NVIDIA benchmark](https://nvidia.github.io/daqiri/benchmarks/performance-dgx-spark/)

## Six practical points

- Measure data capture, local classification, and cloud processing at their own boundaries.
- Track recall, missed anomalies, and escalation load alongside receive throughput.
- Evaluate changes on held-out data and keep a sample of the observations triaged locally.
- Keep uncertain labels under review before they enter a training set.
- Check model quality on representative data before switching versions, and retain a known-good version.
- Measure full latency and recovery behavior under backlog or connectivity loss before unattended use.

## Sources and verification scope

- Todd Fortier et al., [*Edge-to-cloud AI for the autonomous lab with NVIDIA DAQIRI and AWS*](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/), AWS Physical AI Blog, 2026-12-11. Checked on 2026-12-14 JST. The [submitted Japan URL](https://aws.amazon.com/jp/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/) served the English body at the time of checking.
- Compared the article with the pinned [sample README](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/blob/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/README.md), [November 16 run summaries](https://github.com/aws-samples/sample-daqiri-hybrid-edge-to-cloud/tree/87acf9ea2fa0277bcd28cdfc07f24182d144bb67/data/results/demo_1794883983), and [NVIDIA’s DGX Spark performance report](https://nvidia.github.io/daqiri/benchmarks/performance-dgx-spark/). The public logs document vendor measurements. The prototype was not rerun, and production accuracy, long-duration operation, and combined throughput were not independently verified. A checksum verifies the transferred bytes against the published reference. Scientific validity and model suitability require separate validation. [AWS article](https://aws.amazon.com/blogs/physical-ai/edge-to-cloud-ai-for-the-autonomous-lab-with-nvidia-daqiri-and-aws/)

## Related note

[Google Cloud’s agent topologies](2026-google-cloud-agent-topologies.md) discusses how to place execution and independent verification across trust boundaries.
