**English** | [日本語](2026-the-shop-mitnc-license.ja.md)

# MITNC-1.0, the Anthropic exclusion, and independent tool use

## Overview

The Shop’s MIT + NO CLAUDE License is a custom source-available license that excludes Anthropic and related parties from its grant. The author cites Anthropic’s decision to restrict LLM pretraining research on the next Opus while exempting internal research models from those measures. Section 2(c) qualifies what the title might suggest about independent developers using Claude. [README](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/README.md) · [License text](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) · [Anthropic announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## Six practical points

1. Distinguish this license from standard MIT in dependency inventories. MIT broadly grants permission to recipients. MITNC excludes a named organization, conflicting with the Open Source Definition’s prohibition on discrimination against people or groups in clause 5. The author describes it as source-available. [MIT text](https://opensource.org/license/mit) · [OSI definition](https://opensource.org/osd)
2. Identify whose interests the use serves. Section 2(a) covers Anthropic, defined affiliates, and personnel or contractors acting on their behalf, among others. The provision on systems the companies own, operate, or control applies to the extent those systems operate for their benefit. [Section 2](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
3. Separate tool choice from provider rights. Section 2(c) preserves independent users’ choice of services for their own non-Anthropic purposes without granting Anthropic rights to retain, train on, or evaluate the work. Public hosting alone does not breach this section. For a specific transfer, compare the prohibition on knowingly providing material to excluded parties with the service terms and actual data handling. [Section 2(c)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
4. Track redistribution and derivatives. Section 1 requires preserving notices in copies or substantial portions and carrying Section 2 forward into redistribution, sublicensing, and derivative works. It expressly mentions derived weights, datasets, and benchmarks. Check authority to relicense any upstream material separately. [Section 1](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE) · [Author’s notes](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/README.md)
5. Check reinstatement conditions. Section 2(d) terminates a violator’s rights automatically. Non-excluded licensees regain rights if they cure an unintentional breach within 30 days of written notice. Compliant downstream recipients retain their rights. [Section 2(d)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)
6. Distinguish license metadata from the effect of a rights reservation. `LicenseRef-MITNC-1.0` identifies custom terms. Article 4(3) of EU Directive 2019/790 addresses express reservation by appropriate means. Article 4(4) preserves the application of Article 3’s scientific research exception. [Python packaging specification](https://packaging.python.org/en/latest/specifications/license-expression/) · [Directive, Articles 3–4](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng)

## Sources and verification scope

- On December 20, 2026 JST, we read both files at `the-shop/mitnc` commit `c60939f`, OSI’s MIT text and definition, the relevant EU provisions, Python packaging guidance, and Anthropic’s announcement.
- This reading does not establish whether a particular Claude workflow complies, what legally qualifies as a derivative, whether the terms are enforceable in any jurisdiction, or whether repository publication alone effectively reserves text and data mining rights.

See also [Anthropic’s AI research safeguards](2026-anthropic-ai-research-safeguards.md).

[Theme index](README.md)
