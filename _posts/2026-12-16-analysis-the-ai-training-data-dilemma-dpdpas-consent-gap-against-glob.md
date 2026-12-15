---
title: "The AI Training Data Dilemma: DPDPA's Consent Gap Against Global Standards"
date: 2026-12-16 03:05:47 +0530
categories: [analysis, comparative]
tags: [DPDPA, GDPR, UK ICO, AI Training, Data Privacy, comparative]
---

The rapid scaling of artificial intelligence models has forced a global reckoning over how privacy laws govern the ingestion of massive datasets. For India-first entities, the Digital Personal Data Protection Act, 2023 (DPDPA) establishes a uniquely strict paradigm centered almost entirely on explicit consent. When evaluated against the European Union’s General Data Protection Regulation (GDPR) and the United Kingdom’s Information Commissioner’s Office (ICO) regulatory stance, India’s statutory framework reveals significant structural gaps regarding AI training data, creating distinct compliance trade-offs.

## The Statutory Anchor: DPDPA's Deemed-Consent Limits

Under Section 6 of the DPDPA, the processing of personal data requires either clear, affirmative consent or specific grounds of deemed consent. While Section 7(a) permits processing when a data principal voluntarily provides their data for a specified purpose without opting out, this provision fails to comfortably accommodate modern machine learning workflows. Scraping public web data, or repurposing legacy corporate databases to train generative models, rarely satisfies the strict statutory thresholds of notice and purpose limitation outlined in Section 5. 

Furthermore, the DPDPA is largely silent on the application of a legitimate interest balancing test for commercial or technological research. Unlike sectoral regulations or financial guidelines issued by the Reserve Bank of India that mandate strict data localization or restrict secondary use, the DPDPA does not provide a flexible statutory mechanism to justify AI model training without securing prior, granular consent from every individual whose data is embedded in the training corpus.

## The European Comparison: GDPR Article 6(1)(f) and Legitimate Interests

In contrast to India's consent-centric model, the EU GDPR provides a built-in safety valve for data-intensive technologies through Article 6(1)(f). This provision allows organizations to process personal data without explicit consent if it is necessary for the purposes of legitimate interests pursued by the controller or a third party, provided those interests are not overridden by the fundamental rights and freedoms of the data subjects. 

European jurisprudence and regulatory commentary have historically permitted developers to rely on legitimate interests for public web scraping and algorithmic training, subject to rigorous Data Protection Impact Assessments (DPIAs) and the provision of an effective right to object under Article 21. Where Indian law creates a high compliance barrier by demanding affirmative opt-in consent for virtually all primary processing, the GDPR offers a calibrated risk-management approach that weighs the societal or commercial utility of AI innovation against individual privacy harm.

## UK ICO Guidance and Pragmatic Risk Balancing

The UK ICO occupies an intermediate position, offering nuanced regulatory guidance that bridges rigid statutory text and the practical realities of AI development. While the UK GDPR mirrors the EU framework via Article 6(1)(f), the ICO’s specialized guidance on AI and data protection emphasizes that reliance on legitimate interests requires developers to document a three-part test: identifying a legitimate aim, demonstrating necessity, and balancing the impact on individuals.

Crucially, the ICO acknowledges that obtaining individual consent for web-scraped training data is often technically impossible, pushing developers toward transparency, robust anonymization techniques, and the provision of accessible opt-out mechanisms after ingestion. Indian statutory provisions, under the DPDPA, lack this administrative flexibility. Because the Data Protection Board of India has not yet issued comprehensive subordinate rules detailing exemptions for technological research or public data scraping, Indian AI developers face legal uncertainty that their UK and EU counterparts manage through established regulatory guidance.

## Comparative Trade-Offs: Strictness Versus Innovation Velocity

Analyzing these frameworks highlights distinct regulatory trade-offs. The DPDPA prioritizes absolute individual autonomy and control, establishing a regime where unauthorized ingestion of personal data for AI training carries severe financial penalties under Section 33. This makes Indian law stricter in terms of statutory options, leaving virtually no room for argument based on commercial utility unless the data is fully anonymized prior to collection—a threshold that remains technically challenging for generative AI models prone to memorization.

Conversely, the GDPR and UK frameworks accept a higher degree of initial data ingestion under controlled legal justifications, shifting the regulatory burden toward post-collection safeguards, transparency, and data subject rights enforcement. While this foreign approach lowers the friction for early-stage AI research, it introduces complex legal disputes regarding what constitutes a valid "legitimate interest" in the context of mass surveillance and generative modeling.

## Practical Takeaway

General Counsels and DPOs operating within India must adopt a conservative posture regarding AI training pipelines. Because the DPDPA lacks a legitimate interest equivalent to GDPR Article 6(1)(f) and the ICO's balancing flexibility, relying on scraped internet data or secondary customer datasets without explicit, informed consent under Section 6 exposes companies to immense regulatory liability. Organizations should audit their training corpora, prioritize synthetic data generation, secure explicit licensing agreements for proprietary datasets, or process data exclusively through verified anonymization pipelines that fall outside the material scope of the DPDPA entirely.
