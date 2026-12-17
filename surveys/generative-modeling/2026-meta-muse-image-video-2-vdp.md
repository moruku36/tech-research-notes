**English** | [日本語](2026-meta-muse-image-video-2-vdp.ja.md)

# Meta’s Muse Image 2 and Muse Video 2 in vulnerability disclosure reporting

## Overview

Meta announced Muse Image 2 and Muse Video 2 on December 16, 2026 for creative work in Muse and developer workflows through the Meta Model API and Muse Code. Image 2 generates and edits still images. Video 2 produces clips with sound and can edit or extend footage. For a vulnerability disclosure program (VDP), their potential use is clearly labeled illustrations made from synthetic inputs. Evidence of observed behavior comes from the actual capture and supporting records. [Meta announcement](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/) · [Meta research examples](https://research.meta.ai/blog/muse-video2-and-image2) · [Bugcrowd reporting guide](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/)

## Six practical points

1. Use Image 2 for supplementary illustrations. The API accepts text and up to ten reference images for editing or combining. If a report benefits from a diagram, use fictional labels or dummy data and label the result as an AI-generated illustration. [Image API](https://dev.meta.ai/docs/muse-image)
2. Use Video 2 only for explanatory media that can be clearly separated from a recording. One API job returns a 4–30-second audio-enabled clip. The extension and edit features generate footage, so any generated segment should be visibly identified as an illustration. [Video API](https://dev.meta.ai/docs/muse-video)
3. Base the proof attachment on a recording of actual observed behavior. Keep the original in a location allowed by the program. Prepare a copy using local, conventional redaction or annotations where necessary, disclose edits that affect what the reviewer sees, and use the program’s submission channel. [Bugcrowd reporting guide](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/) · [Bugcrowd disclosure policy](https://docs.bugcrowd.com/researchers/disclosure/disclosure/)
4. Check the program’s evidence requirements. Bugcrowd recommends screenshots or video that show the behavior on the program owner’s system. HackerOne requires a validated, reproducible report and treats a video attachment alone as insufficient. Keep the relevant written context and appropriately sanitized records with the capture. [Bugcrowd reporting guide](https://docs.bugcrowd.com/researchers/reporting-managing-submissions/reporting-a-bug/) · [HackerOne Code of Conduct](https://www.hackerone.com/policies/code-of-conduct)
5. Keep nonpublic findings and sensitive captures in approved channels. Meta documents zero data retention for eligible Image 2 requests on enabled teams, subject to its terms and request-format limits. Video 2 is outside that coverage. The Video API says finished clips remain available for 30 days after the job ends. Check permission and data handling before sending any source material to a cloud editor. [Meta ZDR help](https://dev.meta.ai/help/policies-and-privacy/zero-data-retention) · [Video API](https://dev.meta.ai/docs/muse-video)
6. Use provenance as a record of origin and edits. A label or Content Credential can help the reviewer identify how media was made. The factual basis for the finding is the actual capture and corroborating records. Check that sensitive information is absent from the submitted copy, including its audio and visible metadata. [C2PA explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html)

## Sources and verification scope

- On December 18, 2026 JST, reviewed Meta’s release and research examples, the image and video API docs, the ZDR help page, and HackerOne and Bugcrowd’s published guidance. The examples show creative features. The applicability of an illustrative attachment depends on the specific program’s policy. [Release](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/) · [Research examples](https://research.meta.ai/blog/muse-video2-and-image2)
- No images or videos were generated and no reports were submitted. Report acceptance, exact data handling under a specific contract, and provenance availability for every export path remain unverified here.

Related notes cover [provenance in Google’s December platform update](../articles/2026-google-cloud-gemini-december-platform-updates.md) and [Anthropic EFS storage and ZDR scope](../security-governance/2026-anthropic-efs-customer-zdr.md).

[Theme index](README.md)
