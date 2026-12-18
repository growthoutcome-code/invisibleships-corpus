---
id: IS-EVD-2024-08-22-ANALYSIS-SYSTEM-LEVEL-AI-ANNOUNCED-BY-MAJOR-PLATFORMS-IN-2024-COMPLICATES-CONSENT-AND-DATA-FLOWS-ESPECIALLY-ON-WORK-DEV
slug: 2024-08-22-analysis-system-level-ai-announced-by-major-platforms-in-2024-complicates-consent-and-data-flows-especially-on-work-dev
title: "Evidence: System-level AI announced by major platforms in 2024 complicates consent and data flows, especially on work devices"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2024-08-22-ANALYSIS-SYSTEM-LEVEL-AI-ANNOUNCED-BY-MAJOR-PLATFORMS-IN-2024-COMPLICATES-CONSENT-AND-DATA-FLOWS-ESPECIALLY-ON-WORK-DEV
news_file: news/IS_NEWS_2024-08-22-analysis-system-level-ai-announced-by-major-platforms-in-2024-complicates-consent-and-data-flows-especially-on-work-dev.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/privacy-roundup-from-summer-developer-conference-season-2024/
archived_url: 
captured: 2026-12-17T08:16:15Z
capture_status: captured
http_status: 200
article_author: "Privacy Roundup"
published: 2024-08-22
public_domain: false
text_sha256: d8d98ff132d30b4e252b23a6af41d37272b41986c7ff1f819595fcd9b31fb9da
current_sha256: d8d98ff132d30b4e252b23a6af41d37272b41986c7ff1f819595fcd9b31fb9da
last_checked: 2026-12-17
raw_record: "Supabase news_snapshots, slug 2024-08-22-analysis-system-level-ai-announced-by-major-platforms-in-2024-complicates-consent-and-data-flows-especially-on-work-dev, page SHA-256 86d21b11a2cf892ecc21834cb2cbc272bf1f982bafbb7bce46a324ed7869ec4a"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-17; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: System-level AI announced by major platforms in 2024 complicates consent and data flows, especially on work devices

**Captured 2026-12-17 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/privacy-roundup-from-summer-developer-conference-season-2024/](https://fpf.org/blog/privacy-roundup-from-summer-developer-conference-season-2024/).

- **Original:** [https://fpf.org/blog/privacy-roundup-from-summer-developer-conference-season-2024/](https://fpf.org/blog/privacy-roundup-from-summer-developer-conference-season-2024/)
- **Written by:** Privacy Roundup
- **Published (as stated by the source):** 2024-08-22
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2024-08-22-analysis-system-level-ai-announced-by-major-platforms-in-2024-complicates-consent-and-data-flows-especially-on-work-dev.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `d8d98ff132d30b4e252b23a6af41d37272b41986c7ff1f819595fcd9b31fb9da`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `86d21b11a2cf892ecc21834cb2cbc272bf1f982bafbb7bce46a324ed7869ec4a`).

## Captured text

# Privacy Roundup from Summer Developer Conference Season 2024

Ahh, summer. A time for hot dogs, swimming pools, and software developer conferences. For third-party application developers to deliver new tools with the best features for the lucrative fall quarter, they must have access to all the APIs and tools by the summer before. This has meant that early summer has become known as a time for announcements from the major big tech platforms.

Anyone even remotely adjacent to the tech industry can probably tell you the main takeaway emphasized by Google, Microsoft, and Apple in their respective developer conferences using just two words: Artificial Intelligence. If the last couple of years have been building hype for AI, this summer’s developer conference season may be seen as a turning point from research to reality, as all three companies emphasized significant investments to bring AI to practically every platform. Google, Microsoft, and Apple all announced major new developments and initiatives around AI that impact privacy.

Taken holistically, three main takeaways emerge for privacy professionals from the announcements made this summer, and we’re going to cover each of them. First, every platform will have some AI integrations that require privacy risk analysis. Second, privacy risks from AI are more likely to be realized because AI will be an integrated system-level feature rather than an application-level or user-level add-on. Third, major privacy-relevant announcements were not limited to AI, but include changes to password management and advertising on Apple systems.

### **AI is front and center for all platforms, with a significant focus on hardware advancements that can limit privacy risks**

Google, Microsoft, and Apple each advanced a vision of multi-model AI as a central focus for developers and users of their platforms, including through deep integrations of AI into existing software and hardware. As the platforms prioritize AI, these updates will also impact the shape of privacy protections that users expect in years to come. For example, smaller AI models that can be executed locally and hardware advancements that enable on-device processing can limit privacy risks by eliminating the need to share data with cloud providers or third parties to take advantage of AI capabilities.

Google’s vision presented at I/O emphasized their development of LLMs at a variety of sizes, from [Gemini Ultra](https://deepmind.google/technologies/gemini/ultra/) (a large but slow model capable of handling inputs with multiple millions of tokens) to [Gemini Flash](https://deepmind.google/technologies/gemini/flash/) (a lightweight, fast, and efficient model that is only capable of handling more limited inputs). Google also announced a series of LLM-based AI models designed to fill the gap between these two, including a general purpose model ([Gemini Pro](https://deepmind.google/technologies/gemini/pro/)); an embeddable model that [will be built directly into Google’s Chrome browser](https://www.theverge.com/2024/5/14/24155382/google-gemini-ai-chrome-nano-io) and could allow web developers to perform queries without requiring a network connection ([Gemini Nano](https://deepmind.google/technologies/gemini/nano/)); a text-to-video generation model ([Veo](https://deepmind.google/technologies/veo/)); and a new iteration on their text-to-image generation model ([Imagen 3](https://deepmind.google/technologies/imagen-3/)). Google engineers have also announced several open models ([Gemma 2B and 7B](https://io.google/2024/explore/c4548a0b-3646-4651-8c06-7a4c99b2baca/); [CodeGemma](https://www.kaggle.com/models/google/codegemma); and [PaliGemma](https://www.kaggle.com/models/google/paligemma)). The privacy tradeoff of model size is this: the smaller the model, the easier it is to operate locally. Large models are more efficiently operated in a cloud environment as a service, requiring data to be transferred to a third-party.

Google also emphasized the capabilities for each of their models. With the exception of Veo and Imagen 3, Google’s models are natively multi-modal. Multi-modality means that each tool will have the capacity to interact in text, images, audio, or other input modalities. This shift is part of a [larger trend](https://www.wired.com/story/immersive-technology-artificial-intelligence-disinformation/) of integrating AI into a variety of form factors, that also brings new challenges related to transparency and accuracy. Google also emphasized context size for each model. Context size refers to the amount data that can be provided to an AI model, with a larger context size generally leading to more coherent and responsive results. Sissie Hsiao said during the Google I/O Keynote that this large context window will allow people to “tackle complex problems that were previously unimaginable.” The more capable the model, the more data privacy concerns are implicated because a more capable model can treat a wider range of data as valid inputs.

Meanwhile, Microsoft and Apple emphasized deep integrations of AI into existing software and hardware. Microsoft’s vision may have best been summarized by [Satya Nadella in an interview with the Wall Street Journal](https://www.youtube.com/watch?v=uHEPBzYick0) after [Microsoft Build](https://build.microsoft.com/en-US/home) where he said: “The future I see is a computer that understands me versus a computer that I have to understand.” This vision was also [among the first things Nadella mentioned in his keynote](https://youtu.be/8OviTSFqucI?si=3Ven49VBqbQsglPg), and it was emphasized with both hardware integrations and Windows integrations of AI. At WWDC, Apple’s announcements centered on “[Apple Intelligence](https://www.apple.com/apple-intelligence/),” which follows an approach Apple has [developed as part of their culture](https://www.washingtonpost.com/opinions/2024/06/24/apple-ai-iphone-chatgpt/) of “[start\[ing\] with the customer experience and work\[ing\] backwards to the technology](https://www.youtube.com/watch?v=oeqPrUmVz-o)”. Microsoft and Apple also announced separate partnerships with OpenAI, making [OpenAI’s announcement of GPT-4o](https://openai.com/index/gpt-4o-and-more-tools-to-chatgpt-free/) worth following closely because it will be integrated in both the Microsoft and Apple ecosystems.

In presenting their new developer tools, all three companies emphasized a focus on “responsible AI.” Google outlined several [new and expanded safeguards](https://blog.google/technology/ai/google-responsible-ai-commitment-update/) for AI at Google I/O. Microsoft held a [breakout session on responsibly operationalizing AI](https://techcommunity.microsoft.com/t5/microsoft-developer-community/microsoft-build-2024-essential-guide-for-ai-developers-at/ba-p/4144562) and highlighted their [Responsible AI Transparency report](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/responsible-aI-transparency-report-2024.pdf) released earlier in the month. Apple tied their Apple Intelligence approach to their [four principles for responsible AI development](https://machinelearning.apple.com/research/introducing-apple-foundation-models). If AI is to be a part of every user’s typical daily use of computing systems, then it must be done responsibly.

Each company made this clear and outlined the implications of this for developers using their tools. For example, any cloud-based approach to AI highlights the fundamental privacy tension at the core of AI-based computing: the more data the AI has access to, the better the results it can provide. On-device processing limits the personal data sent to third parties to produce AI-based results. However, an on-device approach is limited by the model size and computational capabilities of the hardware, but it can handle less complex queries with fewer privacy and security implications. Based on the announcements and developer tool lineups, all three companies understand and are attempting to account for these tradeoffs.

### **More AI tools being integrated as system-level features will bring novel privacy challenges for platforms**

Google, Microsoft, and Apple have laid out a vision of AI that is deeply integrated into many products and features, including many system-level integrations. System-level integration, whether done with embedded AI models, hardware-supported AI, or operating system integrations, may bring benefits to both developers and users. Users may benefit from system-level summarization or re-writing tools, for example. Developers unfamiliar with AI but using system-provided software developer kits may be able to incorporate these integrations with minimal configuration and coding. At the same time, system-level AI integrations add challenges for platforms seeking to navigate how to communicate and record consent preferences for the flow of information needed to power such features, particularly in the context of workplace-assigned or government-assigned devices.

Microsoft’s hardware integrations and Windows integrations were central to their pitch to developers on their support for AI. Let’s start with hardware integration because more AI-capable local hardware means less data would have to leave the device for third party AI services. Microsoft is using the [Snapdragon X Elite and Snapdragon X Pro](https://www.tomsguide.com/computing/cpus/weve-just-benchmarked-the-first-snapdragon-x-elite-laptops-apple-and-intel-are-on-notice) line of chips on their [newly-announced CoPilot Plus PCs and Surface Pro devices](https://www.microsoft.com/en-us/surface/do-more-with-surface/advantages-of-copilot-plus-pcs). For comparison, Apple’s M4 Neural Engine is capable of [38 trillion operations per second](https://9to5mac.com/2024/05/30/m4-vs-m3-and-m2-apple-silicon/), whereas the neural processing unit in the Snapdragon X Elite is capable of [45 trillion operations per second](https://www.anandtech.com/show/21445/qualcomm-snapdragon-x-architecture-deep-dive). Microsoft’s support for and inclusion of this line of chips in their upcoming products signals both their seriousness about hardware integration for AI tasks and their recognition that on-device processing is a win for privacy and security.

The other clear focus of Microsoft’s announcements is Windows integration. Building AI into the operating system makes it easier for developers to take advantage of the technology and easier for users to have consistent expectations about how their data will be used. Nadella compared their announcement of the [Windows Copilot Runtime](https://learn.microsoft.com/en-us/windows/ai/overview), which is a system-level set of libraries that software developers can use to integrate AI into their native Windows applications, to the Win32 libraries that have been core to Windows application development since the mid 1990s. Better integration of AI leads to more use of AI, raising the stakes of AI-focused privacy risk analysis.

Similarly, Apple’s on-device processing can be seen in a handful of tools, including Image Playground, a tool for generating images in a restricted set of styles that is [available system-wide and accessible anywhere that an image could serve as a valid input](https://appleinsider.com/articles/24/06/10/apples-image-playground-is-a-new-system-wide-ai-powered-image-generation-tool), including Messages. Apple also introduced on-device, system-wide, [text tools for language,](https://www.apple.com/newsroom/2024/06/introducing-apple-intelligence-for-iphone-ipad-and-mac/) including proofreading, rewriting, and summarizing text. On-device [photo and video editing and curation tools](https://techcrunch.com/2024/06/10/apple-revamps-its-photos-app-for-ios-18/) round out their consumer-facing take on AI. Note that these on-device AI examples are less open-ended and more task- or use case-oriented, making privacy tradeoffs clearer.

Apple’s [changes to Siri](https://techcrunch.com/2024/06/10/apple-gives-siri-a-makeover/) are perhaps the clearest example of Apple’s focus on system integration. First released in 2011, Apple has announced major changes to Siri to support a more integrated user experience with two clear privacy protections for cloud-based AI. Apple’s first privacy protection is called [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/), which isolates computation to provide data protection during cloud-based computations. The [details of this architecture are complex](https://x.com/matthew_d_green/status/1800291897245835616?t=ZQnjq21UwtfaHN2m33TKpA&s=19), but the goal is simple: to provide the most trustworthy “Apple Intelligence” experience possible. Apple’s second cloud-based AI privacy protection relates to their announced [partnership with OpenAI](https://openai.com/index/openai-and-apple-announce-partnership/) to handle queries that cannot be performed within the Apple Intelligence ecosystem. Siri will prompt users before sending any data or queries to OpenAI, making users aware of any OpenAI processing before it happens.

Key data privacy principles, including data minimization, purpose limitation, and respect for data context (i.e., recognition of data as sensitive or non-sensitive) can sometimes be in direct tension with always-accessible AI services, particularly those that would send input information to third-party servers as context for an AI prompt. In some cases, AI features being announced will rely on strictly on-device processing or processing within a trusted execution environment. In others, however, the data may be sent to the platform to process queries or requests, but that transfer may not always be obvious with respect to basic system-level integrations, even if the transfer may contain confidential or personal information that would implicate data protection laws.

As AI services are more widely used, the amount and scope of data provided to them in the form of user queries from the products and systems that support them will grow, raising overall organizational risk while simultaneously making on-device processing a more valuable risk mitigation tool. Privacy professionals will have to consider carefully whether and how to enable these services for their organizations, especially with respect to workplace and government-assigned devices, while individuals will have to be cognizant of what data is required for their interactions with AI interfaces, particularly when working on a business-owned computer.

### **Major privacy announcements aren’t limited to AI**

Amongst so much AI-related news, there were two significant announcements from Apple unrelated to AI but that directly impact privacy: Apple Passwords, and AdAttributionKit.

Apple introduced a [new Passwords application](https://9to5mac.com/2024/07/17/hands-on-heres-the-new-passwords-app-in-ios-18/), which replaced iCloud Keychain and competes more directly with third-party applications like LastPass and 1Password. Anyone interested in [locking or hiding applications](https://9to5mac.com/2024/06/10/ios-18-includes-these-new-privacy-features-lock-and-hide-apps-improved-contact-permissions-more/) on their iOS device, will soon have the ability to hand their phone to someone else and be assured that sensitive data and applications will remain protected. Passkeys will get another opportunity to replace passwords as Apple will enable by default a new feature to automatically [transition from passwords to passkeys](https://developer.apple.com/videos/play/wwdc2024/10125/) on iOS and macOS.

Finally, an Apple announcement with serious impact for privacy professionals: Apple introduced [AdAttributionKit](https://developer.apple.com/documentation/AdAttributionKit), which introduces a new approach for advertising attribution on both iOS and the web. It can be [configured to work with SKAdNetwork](https://developer.apple.com/documentation/adattributionkit/adattributionkit-skadnetwork-interoperability) but it has been received as a [replacement for all attribution functions](https://www.adexchanger.com/mobile/apple-is-quietly-replacing-skadnetwork-and-pcm-with-a-new-ad-attribution-framework/). All data involved is subject to “crowd anonymity,” which is Apple’s approach to privacy protection by adding statistical noise to potentially identifiable data. Apple has also made this framework app store agnostic, which means that it should allow attributions for advertisements on apps installed via [alternative app marketplaces](https://www.theverge.com/24100979/altstore-europe-app-marketplace-price-games). This aligns with efforts from other large platforms to navigate new solutions for advertising that are less reliant on sharing third-party data across the advertising ecosystem. At the same time, it solidifies some of the differences between Apple’s approach and that taken by Google, which recently announced a shift in direction for deprecation of third party cookies.

### **Summary**

Major developer conferences showcased AI as the dominant theme this summer, with Google, Microsoft, and Apple each announcing significant AI integrations across their platforms. Privacy professionals face challenges in assessing AI-related privacy risks, and those challenges must be addressed as AI transitions from isolated applications into deeply embedded system functions.

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [Gemini Ultra](https://deepmind.google/technologies/gemini/ultra/)
2. [Gemini Flash](https://deepmind.google/technologies/gemini/flash/)
3. [Gemini Pro](https://deepmind.google/technologies/gemini/pro/)
4. [will be built directly into Google’s Chrome browser](https://www.theverge.com/2024/5/14/24155382/google-gemini-ai-chrome-nano-io)
5. [Gemini Nano](https://deepmind.google/technologies/gemini/nano/)
6. [Veo](https://deepmind.google/technologies/veo/)
7. [Imagen 3](https://deepmind.google/technologies/imagen-3/)
8. [Gemma 2B and 7B](https://io.google/2024/explore/c4548a0b-3646-4651-8c06-7a4c99b2baca/)
9. [CodeGemma](https://www.kaggle.com/models/google/codegemma)
10. [PaliGemma](https://www.kaggle.com/models/google/paligemma)
11. [larger trend](https://www.wired.com/story/immersive-technology-artificial-intelligence-disinformation/)
12. [Satya Nadella in an interview with the Wall Street Journal](https://www.youtube.com/watch?v=uHEPBzYick0)
13. [Microsoft Build](https://build.microsoft.com/en-US/home)
14. [among the first things Nadella mentioned in his keynote](https://youtu.be/8OviTSFqucI?si=3Ven49VBqbQsglPg)
15. [Apple Intelligence](https://www.apple.com/apple-intelligence/)
16. [developed as part of their culture](https://www.washingtonpost.com/opinions/2024/06/24/apple-ai-iphone-chatgpt/)
17. [start\[ing\] with the customer experience and work\[ing\] backwards to the technology](https://www.youtube.com/watch?v=oeqPrUmVz-o)
18. [OpenAI’s announcement of GPT-4o](https://openai.com/index/gpt-4o-and-more-tools-to-chatgpt-free/)
19. [new and expanded safeguards](https://blog.google/technology/ai/google-responsible-ai-commitment-update/)
20. [breakout session on responsibly operationalizing AI](https://techcommunity.microsoft.com/t5/microsoft-developer-community/microsoft-build-2024-essential-guide-for-ai-developers-at/ba-p/4144562)
21. [Responsible AI Transparency report](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/responsible-aI-transparency-report-2024.pdf)
22. [four principles for responsible AI development](https://machinelearning.apple.com/research/introducing-apple-foundation-models)
23. [Snapdragon X Elite and Snapdragon X Pro](https://www.tomsguide.com/computing/cpus/weve-just-benchmarked-the-first-snapdragon-x-elite-laptops-apple-and-intel-are-on-notice)
24. [newly-announced CoPilot Plus PCs and Surface Pro devices](https://www.microsoft.com/en-us/surface/do-more-with-surface/advantages-of-copilot-plus-pcs)
25. [38 trillion operations per second](https://9to5mac.com/2024/05/30/m4-vs-m3-and-m2-apple-silicon/)
26. [45 trillion operations per second](https://www.anandtech.com/show/21445/qualcomm-snapdragon-x-architecture-deep-dive)
27. [Windows Copilot Runtime](https://learn.microsoft.com/en-us/windows/ai/overview)
28. [available system-wide and accessible anywhere that an image could serve as a valid input](https://appleinsider.com/articles/24/06/10/apples-image-playground-is-a-new-system-wide-ai-powered-image-generation-tool)
29. [text tools for language,](https://www.apple.com/newsroom/2024/06/introducing-apple-intelligence-for-iphone-ipad-and-mac/)
30. [photo and video editing and curation tools](https://techcrunch.com/2024/06/10/apple-revamps-its-photos-app-for-ios-18/)
31. [changes to Siri](https://techcrunch.com/2024/06/10/apple-gives-siri-a-makeover/)
32. [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/)
33. [details of this architecture are complex](https://x.com/matthew_d_green/status/1800291897245835616?t=ZQnjq21UwtfaHN2m33TKpA&s=19)
34. [partnership with OpenAI](https://openai.com/index/openai-and-apple-announce-partnership/)
35. [new Passwords application](https://9to5mac.com/2024/07/17/hands-on-heres-the-new-passwords-app-in-ios-18/)
36. [locking or hiding applications](https://9to5mac.com/2024/06/10/ios-18-includes-these-new-privacy-features-lock-and-hide-apps-improved-contact-permissions-more/)
37. [transition from passwords to passkeys](https://developer.apple.com/videos/play/wwdc2024/10125/)
38. [AdAttributionKit](https://developer.apple.com/documentation/AdAttributionKit)
39. [configured to work with SKAdNetwork](https://developer.apple.com/documentation/adattributionkit/adattributionkit-skadnetwork-interoperability)
40. [replacement for all attribution functions](https://www.adexchanger.com/mobile/apple-is-quietly-replacing-skadnetwork-and-pcm-with-a-new-ad-attribution-framework/)
41. [alternative app marketplaces](https://www.theverge.com/24100979/altstore-europe-app-marketplace-price-games)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2024/08/shutterstock_2359936611-300x159.jpg](https://fpf.org/wp-content/uploads/2024/08/shutterstock_2359936611-300x159.jpg). Description: ai,artificial,intelligence.,business,woman,using,ai,technology,for,data
2. [https://fpf.org/wp-content/uploads/2024/07/Screenshot-2024-07-15-at-11.06.52 AM-300x221.png](https://fpf.org/wp-content/uploads/2024/07/Screenshot-2024-07-15-at-11.06.52 AM-300x221.png). Description: computer chip
3. [https://fpf.org/wp-content/uploads/2024/04/google.apple-on-mobile-300x200.jpg](https://fpf.org/wp-content/uploads/2024/04/google.apple-on-mobile-300x200.jpg). Description: google apple apps on mobile

## Change log

- **2026-12-17:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
