---
id: IS-EVD-2025-08-21-ANALYSIS-CHATBOTS-THAT-REMEMBER-YOU-AND-CHATBOTS-THAT-SEEM-LIKE-SOMEONE-TWO-SEPARATE-TRENDS-IN-CONVERSATIONAL-AI
slug: 2025-08-21-analysis-chatbots-that-remember-you-and-chatbots-that-seem-like-someone-two-separate-trends-in-conversational-ai
title: "Evidence: Chatbots that remember you and chatbots that seem like someone: two separate trends in conversational AI"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2025-08-21-ANALYSIS-CHATBOTS-THAT-REMEMBER-YOU-AND-CHATBOTS-THAT-SEEM-LIKE-SOMEONE-TWO-SEPARATE-TRENDS-IN-CONVERSATIONAL-AI
news_file: news/IS_NEWS_2025-08-21-analysis-chatbots-that-remember-you-and-chatbots-that-seem-like-someone-two-separate-trends-in-conversational-ai.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/personality-vs-personalization-in-ai-systems-an-introduction-part-1/
archived_url: 
captured: 2026-12-18T07:17:35Z
capture_status: captured
http_status: 200
article_author: "FPF Launches Roundtable Series; Privacy; PETs READ MORE"
published: 2025-08-21
public_domain: false
text_sha256: 6f5308b827c7c38ce06346a9b586d0e98a1c5f404bfdbd4761d25221ef42362d
current_sha256: 6f5308b827c7c38ce06346a9b586d0e98a1c5f404bfdbd4761d25221ef42362d
last_checked: 2026-12-19
raw_record: "Supabase news_snapshots, slug 2025-08-21-analysis-chatbots-that-remember-you-and-chatbots-that-seem-like-someone-two-separate-trends-in-conversational-ai, page SHA-256 1b1b9e0b3a205cd2a99f32dfa1ea3f7ad2a5adb95852838dede905cf059f361b"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-18; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: Chatbots that remember you and chatbots that seem like someone: two separate trends in conversational AI

**Captured 2026-12-18 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/personality-vs-personalization-in-ai-systems-an-introduction-part-1/](https://fpf.org/blog/personality-vs-personalization-in-ai-systems-an-introduction-part-1/).

- **Original:** [https://fpf.org/blog/personality-vs-personalization-in-ai-systems-an-introduction-part-1/](https://fpf.org/blog/personality-vs-personalization-in-ai-systems-an-introduction-part-1/)
- **Written by:** FPF Launches Roundtable Series; Privacy; PETs READ MORE
- **Published (as stated by the source):** 2025-08-21
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2025-08-21-analysis-chatbots-that-remember-you-and-chatbots-that-seem-like-someone-two-separate-trends-in-conversational-ai.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `6f5308b827c7c38ce06346a9b586d0e98a1c5f404bfdbd4761d25221ef42362d`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `1b1b9e0b3a205cd2a99f32dfa1ea3f7ad2a5adb95852838dede905cf059f361b`).

## Captured text

# “Personality vs. Personalization” in AI Systems: An Introduction (Part 1)

Conversational AI technologies are hyper-personalizing. Across sectors, companies are focused on offering personalized experiences that are tailored to users’ preferences, behaviors, and virtual and physical environments. These range from general purpose LLMs, to the rapidly growing market for LLM-powered AI companions, educational aides, and corporate assistants.

There are clear trends among this overall focus: towards systems with greater personalization to individual users through the collection and inferences of personal information, expansion of short- and long-term “memory,” greater access to systems; and towards systems that have more and more distinct “personalities.” Each of these trends are implicating US law in novel ways, pushing on the bounds of tort, product liability, consumer protection, and data protection laws.

In this first post of a multi-part blog post series, we introduce that there is a distinction between two trends: “**personalization**” and “**personality**.” Both have real-world uses, and subsequent blog posts will unpack these in greater detail and explore concrete risks, and potential risk management for each category.

In general:

- ***Personalization*** refers to features of AI systems that **adapt to an individual user’s preferences, behavior, history, or context**. As conversational AI systems expand in their abilities to infer and retain information, [through a variety of mechanisms](https://cdt.org/insights/its-getting-personal-how-advanced-ai-systems-are-personalized/) (e.g., larger context windows, memory, system prompts, and retrieval augmented generation), and are given greater access to data and content, they raise critical privacy, transparency, and consent challenges.
- ***Personality*** refers to the **human-like traits and behaviors** (e.g., friendly, concise, humorous, or skeptical) that are increasingly a feature of conversational systems. Even without memory or data-driven personalization, the increasingly human-like qualities of interactive AI systems can evoke novel risks, including manipulation, over-reliance, and emotional dependency, which in severe cases has led to [delusional behavior or self-harm](https://www.wsj.com/tech/ai/chatgpt-chatbot-psychology-manic-episodes-57452d14?mod=e2fb&fbclid=IwY2xjawLrgFFleHRuA2FlbQIxMQABHl17MXDQ1Ykov2L4dGcTM0pxgFWYiisXz0sAEnELDN-9IHMD_ihWzuf6lkrN_aem_ZniIzaba3NlKPOF3DVpAmQ).

**How are companies incorporating personalization and personality into their offerings?**

Both concepts can be found among recent public releases by leading general purpose large language model (LLM) providers, which are incorporating elements of both into their offerings:

| Provider | Example of Personalization | Example of Personality | 
| Anthropic | *“A larger context window allows the model to understand and respond to more complex and lengthy prompts, while a smaller context window may limit the model’s ability to handle longer prompts or maintain coherence over extended conversations.” “*[*Learn About Claude – Context Windows*](https://docs.anthropic.com/en/docs/build-with-claude/context-windows)*,” Accessed July 29, 2025, Anthropic* | *“Claude never starts its response by saying a question or idea or observation was good, great, fascinating, profound, excellent, or any other positive adjective. It skips the flattery and responds directly.” “*[*Release Notes – System Prompts – Claude Opus 4*](https://docs.anthropic.com/en/release-notes/system-prompts#may-22th-2025)*,” May 22, 2025, Anthropic* | 
|  | *“\[P\]ersonalization allows Gemini to connect with your Google apps and services, starting with Search, to provide responses that are uniquely insightful and directly address your needs.” “*[*Gemini gets personal, with tailored help from your Google apps*](https://blog.google/products/gemini/gemini-personalization/)*,” Mar. 13, 2025, Google* | *“. . . Gemini Advanced subscribers will soon be able to create Gems — customized versions of Gemini. You can create any Gem you dream up: a gym buddy, sous chef, coding partner or creative writing guide. They’re easy to set up, too. Simply describe what you want your Gem to do and how you want it to respond — like “you’re my running coach, give me a daily running plan and be positive, upbeat and motivating.” Gemini will take those instructions and, with one click, enhance them to create a Gem that meets your specific needs.” “*[*Get more done with Gemini: Try 1.5 Pro and more intelligent features*](https://blog.google/products/gemini/google-gemini-update-may-2024/#context-window)*,” May 14, 2024, Google* | 
| Meta | *“You can tell Meta AI to remember certain things about you (like that you love to travel and learn new language), and it can also pick up important details based on context. For example, let’s say you’re hungry for breakfast and ask Meta AI for some ideas. It suggests an omelette or a fancy frittata, and you respond in the chat to let Meta AI know that you’re a vegan. Meta AI can remember that information and use it to inform future recipe recommendations.” “*[*Building Toward a Smarter, More Personalized Assistant*](https://about.fb.com/news/2025/01/building-toward-a-smarter-more-personalized-assistant/)*,” Jan. 27, 2025, Meta* | *“We’ve been creating AIs that have more personality, opinions, and interests, and are a bit more fun to interact with. Along with Meta AI, there are 28 more AIs that you can message on WhatsApp, Messenger, and Instagram. You can think of these AIs as a new cast of characters – all with unique backstories.” “*[*Introducing New AI Experiences Across Our Family of Apps and Devices*](https://about.fb.com/news/2023/09/introducing-ai-powered-assistants-characters-and-creative-tools/)*,” Sept. 27, 2023, Meta* | 
| Microsoft | *“Memory in Copilot is a new feature that allows Microsoft 365 Copilot to remember key facts about you—like your preferences, working style, and recurring topics—so it can personalize its responses and recommendations over time.” “*[*Introducing Copilot Memory: A More Productive and Personalized AI for the Way You Work*](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-copilot-memory-a-more-productive-and-personalized-ai-for-the-way-you/4432059)*,” July 14, 2025, Microsoft* | *“Copilot Appearance infuses your voice chats with dynamic visuals. Now, Copilot can communicate with animated cues and expressions, making every voice conversation feel more vibrant and engaging.” “*[*Copilot Appearance*](https://copilot.microsoft.com/labs/experiments/copilot-appearance)*,” Accessed Aug. 4, 2024, Microsoft* | 
| OpenAI | *“In addition to the saved memories that were there before, ChatGPT now references your recent conversations to deliver responses that feel more relevant and tailored to you.” “*[*Memory FAQ*](https://help.openai.com/en/articles/8590148-memory-faq)*,” June 4, 2025, OpenAI* | *“Choose from nine lifelike output voices for ChatGPT, each with its own distinct tone and character: Arbor – Easygoing and versatile . . . Breeze – Animated and earnest . . . Cove – Composed and direct . . . Ember – Confident and optimistic . . . Juniper – Open and upbeat . . . Maple – Cheerful and candid . . . Sol – Savvy and relaxed . . . .” “*[*Voice Mode FAQ*](https://help.openai.com/en/articles/8400625-voice-mode-faq)*,” June 3, 2025, OpenAI* | 

There is significant overlap between these two concepts, and specific uses may employ both. We analyze them as distinct trends because they are potentially shaping the direction of law and policy in the US in different ways. As AI systems become more ***personalized***, they are pushing the boundaries of privacy, data protection, and consumer protection law. Meanwhile, as AI systems become more ***human-like, companionate, and anthropomorphized***, they push the boundaries of our social constructs and relationships. Both could have a powerful impact on our fundamental social and legal frameworks.

**Read the next blog in the series**: In our next blog post, we will explore the concepts of “personalization” and “personality” in more detail, including specific uses and the concrete risks these technologies may pose to individuals.

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [through a variety of mechanisms](https://cdt.org/insights/its-getting-personal-how-advanced-ai-systems-are-personalized/)
2. [delusional behavior or self-harm](https://www.wsj.com/tech/ai/chatgpt-chatbot-psychology-manic-episodes-57452d14?mod=e2fb&fbclid=IwY2xjawLrgFFleHRuA2FlbQIxMQABHl17MXDQ1Ykov2L4dGcTM0pxgFWYiisXz0sAEnELDN-9IHMD_ihWzuf6lkrN_aem_ZniIzaba3NlKPOF3DVpAmQ)
3. [*Learn About Claude – Context Windows*](https://docs.anthropic.com/en/docs/build-with-claude/context-windows)
4. [*Release Notes – System Prompts – Claude Opus 4*](https://docs.anthropic.com/en/release-notes/system-prompts#may-22th-2025)
5. [P\]ersonalization allows Gemini to connect with your Google apps and services, starting with Search, to provide responses that are uniquely insightful and directly address your needs.” “*[*Gemini gets personal, with tailored help from your Google apps*](https://blog.google/products/gemini/gemini-personalization/)
6. [*Get more done with Gemini: Try 1.5 Pro and more intelligent features*](https://blog.google/products/gemini/google-gemini-update-may-2024/#context-window)
7. [*Building Toward a Smarter, More Personalized Assistant*](https://about.fb.com/news/2025/01/building-toward-a-smarter-more-personalized-assistant/)
8. [*Introducing New AI Experiences Across Our Family of Apps and Devices*](https://about.fb.com/news/2023/09/introducing-ai-powered-assistants-characters-and-creative-tools/)
9. [*Introducing Copilot Memory: A More Productive and Personalized AI for the Way You Work*](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-copilot-memory-a-more-productive-and-personalized-ai-for-the-way-you/4432059)
10. [*Copilot Appearance*](https://copilot.microsoft.com/labs/experiments/copilot-appearance)
11. [*Memory FAQ*](https://help.openai.com/en/articles/8590148-memory-faq)
12. [*Voice Mode FAQ*](https://help.openai.com/en/articles/8400625-voice-mode-faq)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2025/02/shutterstock_2462546293-300x200.jpg](https://fpf.org/wp-content/uploads/2025/02/shutterstock_2462546293-300x200.jpg). Description: ai,,big,data,,and,business,analytics,icons,represent,the,integration
2. [https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg](https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg). Description: abstract,digital,technology.,connecting,line,and,dot.,artificial,intelligence,vector
3. [https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg](https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg). Description: chatbot,chat,with,ai.,digital,chat,bot.,human,ask,bot.,bot

## Change log

- **2026-12-18:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
