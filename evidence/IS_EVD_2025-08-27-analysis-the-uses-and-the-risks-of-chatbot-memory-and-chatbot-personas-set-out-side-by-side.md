---
id: IS-EVD-2025-08-27-ANALYSIS-THE-USES-AND-THE-RISKS-OF-CHATBOT-MEMORY-AND-CHATBOT-PERSONAS-SET-OUT-SIDE-BY-SIDE
slug: 2025-08-27-analysis-the-uses-and-the-risks-of-chatbot-memory-and-chatbot-personas-set-out-side-by-side
title: "Evidence: The uses and the risks of chatbot memory and chatbot personas, set out side by side"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2025-08-27-ANALYSIS-THE-USES-AND-THE-RISKS-OF-CHATBOT-MEMORY-AND-CHATBOT-PERSONAS-SET-OUT-SIDE-BY-SIDE
news_file: news/IS_NEWS_2025-08-27-analysis-the-uses-and-the-risks-of-chatbot-memory-and-chatbot-personas-set-out-side-by-side.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/personality-vs-personalization-in-ai-systems-specific-uses-and-concrete-risks-part-2/
archived_url: 
captured: 2026-12-18T07:17:48Z
capture_status: captured
http_status: 200
article_author: "FPF Launches Roundtable Series; Privacy; PETs READ MORE"
published: 2025-08-27
public_domain: false
text_sha256: 59bda01d8ab1ca1a9e8fa58dba37a2178fc03aa94044ac56ad6dae9a54faffc7
current_sha256: 59bda01d8ab1ca1a9e8fa58dba37a2178fc03aa94044ac56ad6dae9a54faffc7
last_checked: 2026-12-19
raw_record: "Supabase news_snapshots, slug 2025-08-27-analysis-the-uses-and-the-risks-of-chatbot-memory-and-chatbot-personas-set-out-side-by-side, page SHA-256 24d2acdda94ec85dc7cb5bacd31860849583fe688000de95122b2991b7f3a623"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-18; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: The uses and the risks of chatbot memory and chatbot personas, set out side by side

**Captured 2026-12-18 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/personality-vs-personalization-in-ai-systems-specific-uses-and-concrete-risks-part-2/](https://fpf.org/blog/personality-vs-personalization-in-ai-systems-specific-uses-and-concrete-risks-part-2/).

- **Original:** [https://fpf.org/blog/personality-vs-personalization-in-ai-systems-specific-uses-and-concrete-risks-part-2/](https://fpf.org/blog/personality-vs-personalization-in-ai-systems-specific-uses-and-concrete-risks-part-2/)
- **Written by:** FPF Launches Roundtable Series; Privacy; PETs READ MORE
- **Published (as stated by the source):** 2025-08-27
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2025-08-27-analysis-the-uses-and-the-risks-of-chatbot-memory-and-chatbot-personas-set-out-side-by-side.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `59bda01d8ab1ca1a9e8fa58dba37a2178fc03aa94044ac56ad6dae9a54faffc7`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `24d2acdda94ec85dc7cb5bacd31860849583fe688000de95122b2991b7f3a623`).

## Captured text

# “Personality vs. Personalization” in AI Systems: Specific Uses and Concrete Risks (Part 2)

**This post is the second in a multi-part series on personality versus personalization in AI systems, providing an overview of these concepts and their use cases, concrete risks, legal considerations, and potential risk management for each category. The previous post provided an introduction to personality versus personalization.** 

In AI governance and public policy, the many trends of “personalization” are becoming clear, but often discussed and debated together, despite dissimilar uses, benefits, and risks. This analysis divides the trends more generally into two categories: personalization and personality.

### 1. **Personalization refers to features of AI systems that adapt to an individual user’s preferences, behavior, history, or context.** 

All LLMs are personalized tools insofar as they produce outputs that are responsive to a user’s individual prompts or questions. As these tools evolve, however, they are becoming more personalized by tailoring to a user’s personal information, including information that is directly provided (e.g. through system prompts), or inferred (e.g. memories built from the content of previous conversations). Methods of personalization [can take many different forms](https://cdt.org/insights/its-getting-personal-how-advanced-ai-systems-are-personalized/), including user and system prompts, short-term conversation history, long-term memory (e.g., knowledge bases accessed through retrieval augmented generation), settings, and making post-training changes to the model (e.g., fine tuning).

*Figure 1 – A screenshot of a conversation with Meta AI, which can proactively add details about users to its memory in order to reference them in future conversations*

In general, LLM providers are building greater personalization primarily in response to user demand. Conversational and informational AI systems are often more useful if a user can build upon earlier conversations, such as to explore an issue further or expand on a project (e.g., planning a trip). At the same time, providers also recognize that personalization can drive [greater user engagement, longer session times](https://www.iamdave.ai/blog/how-personalized-ai-chatbots-transform-customer-experiences-in-2025/), and [higher conversion rates](https://www.salesforce.com/marketing/personalization/ai/), potentially creating competitive advantages in an increasingly crowded market for AI tools. In some cases, the motivations are more broadly cultural or societal, with companies positioning their work as [solving the loneliness epidemic](https://theconversation.com/i-tried-the-replika-ai-companion-and-can-see-why-users-are-falling-hard-the-app-raises-serious-ethical-questions-200257) or transforming the workforce.

*Figure 2 – A screenshot of a conversation with Perplexity AI, which has a context window that allows it to recall information previously shared by the user to inform its answers to subsequent queries*

In more specialized applications, customized approaches may be even more valuable. For instance, [an AI tutor](https://annualreport.khanacademy.org/khanmigo#:~:text=While%20AI%20will%20never%20be,they%20are%20going%20off%20track.) might remember a [student’s learning interests](https://blog.khanacademy.org/new-khanmigo-interests/#:~:text=Personalized%20AI%20Learning%20with%20Khanmigo%20Interests,-March%2021%2C%202025&text=Have%20you%20ever%20wondered%20why,learning%20to%20the%20next%20level.) and [level](https://blog.khanacademy.org/you-help-make-khanmigo-better-how-we-enhanced-our-ai-tutor-with-your-feedback/), track progress on specific concepts, and adjust explanations accordingly. Similarly, [writing](https://support.grammarly.com/hc/en-us/articles/23153676821773-Introducing-voice-features) and [coding assistants](https://www.tabnine.com/blog/ai-pair-programming-with-tabnine-top-4-use-cases/) might learn a writer or a developer’s preferred tone, vocabulary, frameworks, conventions, and provide more relevant suggestions over time. For even more personal or sensitive contexts, such as mental health, some researchers argue that an AI system must have [a deep understanding of its user, such as their present emotional state](https://www.semafor.com/article/07/30/2025/brown-university-lab-to-build-ai-that-is-safe-for-therapy?utm_medium=technology&utm_campaign=Artificial+Flavor&utm_source=newsletterlink), in order to be effective.

The kinds of personal information (PI) that an AI system will process in order to personalize offerings to the user will depend on the use case (e.g., tailored [product recommendations](https://www.ibm.com/think/topics/ai-personalization#:~:text=Predictive%20personalization%20uses%20AI%20to,enhancing%20the%20overall%20user%20experience.), [travel itineraries](https://www.techtarget.com/searchenterpriseai/tip/How-AI-personalization-creates-customized-user-experiences#:~:text=ethical%20data%20use.-,AI%20personalization%20techniques,pricing%2C%20chatbots%20and%20predictive%20personalization.) that capture user wants, and [learning experiences](https://www.techtarget.com/searchenterpriseai/tip/How-AI-personalization-creates-customized-user-experiences#:~:text=ethical%20data%20use.-,AI%20personalization%20techniques,pricing%2C%20chatbots%20and%20predictive%20personalization.) that are responsive to a user’s level of understanding and educational limits). Information could include [names, home addresses and contact information, payment details, and user preferences](https://cdt.org/wp-content/uploads/2025/05/2025-05-06-AI-Gov-Lab-How-Advanced-AI-Systems-Are-Personalized-brief-final.pdf). The [cost of maintaining large context windows](https://utkarshkanwat.com/writing/betting-against-agents/?utm_source=tldrnewsletter) may inhibit the degree of personalization possible in today’s systems, as these context windows include all of the previous conversations containing details that systems may refer to in order to tailor outputs.

Despite the potential benefits, personalizing AI products and services involves collecting, storing, and processing user data—raising important privacy, transparency, and consent issues. Some of the data that a user provides to the chatbot or that the system infers from interactions with the user may reflect intimate details about their lives and [even biases and stereotypes](https://www.theatlantic.com/technology/archive/2025/05/inside-the-ai-black-box/682853/?gift=L3y0KQhJkQTqp-6kKj-QLTYMt_bsQe9Zic3PG7h67sA&utm_source=copy-link&utm_medium=social&utm_campaign=share) (e.g., the user is low-income because they live in a particular region). Depending on the system’s level of autonomy over data processing decisions, an AI system (e.g., the latest AI agents) that has received or observed data from users may be more likely to [transmit that information to third parties](https://arxiv.org/abs/2502.02649) in pursuit of accomplishing a task without the user’s permission. For example, contextual barriers to transmitting sensitive data to third parties may break down when a system includes data [revealing a user’s health status in a communication with a work colleague](https://www.techpolicy.press/we-are-not-talking-about-ai-memory-enough/).

**Examples of Concrete Risks Arising from AI Personalization:**

- **Access to, use, and transfer of more data**: Given the personalized design and high informational value of the latest LLM-based companions and chatbots, users are more likely to divulge [intimate details about their lives](https://www.theatlantic.com/technology/archive/2025/05/inside-the-ai-black-box/682853/?gift=L3y0KQhJkQTqp-6kKj-QLTYMt_bsQe9Zic3PG7h67sA&utm_source=copy-link&utm_medium=social&utm_campaign=share), making them potential targets for malicious actors and law enforcement. In addition to creating these risks, the processing of personal data by these systems may lead to [user data’s inadvertent exposure to third parties](https://www.bbc.com/news/articles/cdrkmk00jy0o). While AI companions and chatbots may let users delete information, [deletion may not be effective or cover specific rather than all categories of interaction data](https://helentoner.substack.com/p/personalized-ai-social-media-playbook). Deletion may also be difficult [when user data forms part of model training](https://d3.harvard.edu/the-myth-of-machine-unlearning-the-complexities-of-ai-data-removal/).
- **Intimacy of inferences**: AI companions and chatbots may be able to make more inferences about individuals based on their interactions with the system over time. Users’ [desire to confide in these systems](https://cdt.org/wp-content/uploads/2025/05/2025-05-06-AI-Gov-Lab-How-Advanced-AI-Systems-Are-Personalized-brief-final.pdf), combined with the systems’ [growing agency](https://fpf.org/resource/minding-mindful-machines-ai-agents-and-data-protection-considerations/), may lead to more intimate inferences. Systems with agentic capabilities that act on user preferences (e.g., [shopping assistants](https://www.perplexity.ai)) may have [access to tools](https://storage.googleapis.com/gweb-research2023-media/pubtools/1018686.pdf) (e.g., querying databases, making API calls, interacting with web browsers, and accessing file systems) enabling them to obtain more real-time information about individuals. For example, some agents may take [screenshots of the browser window](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/) in order to populate a virtual shopping cart, from which intimate details about a person’s life could be inferred.
- **Addictive experiences**: While personalizing AI companions and chatbots may make them more useful and contribute to user retention, [it may also give rise to addiction](https://cdt.org/insights/its-getting-personal-how-advanced-ai-systems-are-personalized/). [Tailored outputs and notifications](https://www.404media.co/inside-ai-addiction-support-groups-where-people-try-to-stop-talking-to-chatbots/?utm_source=chatgpt.com) can keep users [more engaged](https://www.washingtonpost.com/technology/2025/05/31/ai-chatbots-user-influence-attention-chatgpt/) and lead them to form strong bonds with an AI companion or chatbot experiences, as [has occurred on social media platforms](https://pmc.ncbi.nlm.nih.gov/articles/PMC11594359/#:~:text=Variable%20reward%20systems%20have%20been,%2C%20and%20anxiety%20%5B3%5D.), but this can have an array of psychological and social impacts on the user (e.g., mental health issues, reduced cognitive function, and deteriorating relationships with friends and family). Vulnerable populations (e.g., minors, [many of whom have used AI companions](https://www.commonsensemedia.org/press-releases/nearly-3-in-4-teens-have-used-ai-companions-new-national-survey-finds)) may be particularly susceptible to this risk due to their level of cognitive development and mental states.
- **Amplification of biases and filter bubbles**: Users may impart their biases to AI companions and chatbots, which, in an effort to customize experiences, [may emulate these world views in future interactions](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Taxonomy-of-Failure-Mode-in-Agentic-AI-Systems-Whitepaper.pdf). The AI companion or chatbot may then validate and reinforce users’ views, heightening polarization and bolstering extreme perspectives. Such behavior can [encourage individuals to take actions that are harmful to themselves and others](https://www.bbc.com/news/technology-67012224).

Practitioners should also understand the concept of “personality” in AI systems, which has its own uses, benefits, and risks.

### 2. **Personality refers to an Al system’s human-like traits or character, including communication styles or even an entire backstory or persona.**

In contrast to personalization, personality can be thought of as the AI system’s “character” or “voice,” which can encompass [tone of voice](https://www.astralcodexten.com/p/the-claude-bliss-attractor) (e.g., accepting, formal, enthusiastic, and questioning), communication style (e.g., concise or elaborate), and sometimes even [an entire backstory](https://youtu.be/8t47wbieqFs?si=oIrnQ8UafRrh56Ud) or [consistent persona](https://www.pcmag.com/news/google-wants-to-build-ai-chatbots-based-on-celebs-influencers-for-some#:~:text=According%20to%20a%20report%20from%20The%20Information%2C,mimic%20celebrities%2C%20YouTube%20influencers%2C%20and%20fictional%20characters.).

Long before LLMs, developers have been interested in giving voice assistants, voice features, and chatbots carefully designed “personalities” in order to increase user engagement and trust. For example, consider the voice options for Apple’s Siri, or Amazon’s Alexa, each of which [were subject to extensive testing to determine user preferences](https://theprint.in/pageturner/excerpt/siri-cortana-alexa-why-our-ais-have-personalities-and-a-female-voice/253526/). [From the cockpits of WWII-era fighters to cars’ automated voice prompts](https://www.cnn.com/2011/10/21/tech/innovation/female-computer-voices), humans have long known that even the gender and tonality of a voice can have a powerful impact on behavior.

This trend is supercharged by rapid advances in LLM’s design, customization, and fine-tuning.  Most general purpose AI system providers have now incorporated personality-like features, whether it is a specific [voice mode](https://help.openai.com/en/articles/8400625-voice-mode-faq), or a [consistent persona](https://www.sesame.com/research/crossing_the_uncanny_valley_of_voice#), or even a [range of “AI companions.”](https://replika.com/) Even if companion-like personalities are not directly promoted as features, users can build them using system prompts and customized design; an early 2023 feature of OpenAI enabled users to create [custom GPTs](https://openai.com/index/introducing-gpts/).

*Figure 3 – An excerpt from a conversation with “Monday” GPT, a custom version of ChatGPT, which embodies the snappy and moody temperament of someone who dreads the first day of the week*

While LLM-based conversational AI systems remain nascent, they are already varying tremendously in personality as a way of offering unique services (e.g. AI “therapists”), [for companionship](https://www.theguardian.com/tv-and-radio/2025/jul/12/i-felt-pure-unconditional-love-the-people-who-marry-their-ai-chatbots?CMP=fb_gu&utm_medium=Social_img&utm_source=Facebook&fbclid=IwY2xjawLfoKpleHRuA2FlbQIxMQABHgFQ8p2CcsoYInzFpqbXFh59z_1MxIiB_s3ZYx-Rsz2ptUtdItp7-WKnvR6F_aem_jFVi9gkfT9giiLgEJnWy0Q#Echobox=1752311340), for entertainment and [gaming](https://inworld.ai/blog/origins-unreal-engine-demo), [social skills development](https://www.perplexity.ai/page/the-best-ai-companions-ai-to-t-ht3zUUoeTgeJ0frSp1hmMg), or simply as a matter of offering choices based on a user’s personal preferences. In some cases, personality-based AIs imitate fictional characters, or even a real (living or deceased) natural person. Monetization opportunities and technological advances, such as larger context windows, will encourage and enable greater and more varied forms of user-AI companion interaction. [Leading technology companies](https://finance.yahoo.com/news/apple-plots-expansion-ai-robots-182112041.html) have indicated that AI companions are a core part of their business strategies over the next few years.

*Figure 4 – An screenshot of the homepage of Replika, a company that offers AI companion experiences that are “always ready to chat when you need an empathetic friend”*

Organizations can design conversational AI systems to emulate human qualities and mannerisms to a greater or lesser degree. For example, laughing at a user’s jokes, utilizing first-person pronouns or [certain word choices](https://www.scientificamerican.com/article/chatgpt-and-gemini-ai-have-uniquely-different-writing-styles/), modulating the volume of a reply for effect, and saying “uhm” or “Mmmmm” in a way that communicates uncertainty. These qualities can be enhanced in systems that are designed to exhibit a more or less complete “identity,” such as personal history, communication style, ethnic or cultural affinity, or consistent worldview. Many factors in an AI system’s [development and deployment will impact its “personality,”](https://www.linkedin.com/pulse/understanding-ai-personalities-how-platforms-shape-human-sadula-iqlnc/) including: its pre-training and post-training datasets, fine-tuning and reinforcement learning, the specific design decisions of its developers, and the guardrails around the system in practice.

The system’s traits and behaviors may flow from either a developer’s efforts at programming a system to adhere to a particular personality, but they may also stem from the expression of a user’s preferences or the result of observations about their behavior (e.g., the system dons an english accent for a user with an IP addresses corresponding with London). However, in the former case, this means that personality in chatbots and AI companions can exist independent from personalization*.*

*Figure 5 – A screenshot from Anthropic Claude Opus 4’s system prompt, which aims to establish a consistent framework for how the system behaves in response to user queries, in this case by avoiding sycophantic tendencies*

Depending on the nature of a system’s anthropomorphized qualities, human beings have a strong tendency to [anthropomorphize these systems](https://arxiv.org/html/2502.14019v1#:~:text=As%20text%20generation%20systems%E2%80%99%20outputs,intervene%20on%20such%20system%20outputs), leading them to attribute to them human characteristics, such as friendliness, compassion, and even love. Users that perceive human characteristics in AI systems may place [greater trust in them](https://link.springer.com/article/10.1007/s43681-024-00419-4) and [forge emotional bonds](https://www.techpolicy.press/before-ai-agents-act-we-need-answers/) with the system. This kind of emotional connection may be especially impactful for [vulnerable populations](https://itif.org/publications/2025/05/21/ai-companions-risk-over-regulation-with-state-legislation/?utm_source=chatgpt.com) like children, the elderly, and those experiencing a mental illness.

While personalities can lead to more engaging and immersive interactions between users and AI systems, the way a conversational AI system behaves with human users—including its mannerisms, style, and whether it embodies a more or less fully formed identity—can raise novel safety, ethical, and social risks, many of which impact evolving laws.

**Examples of Concrete Risks Arising from AI Personality:**

- **Delusional behavior**: Engaging in [sycophantic behavior](https://www.techpolicy.press/artificial-sweeteners-the-dangers-of-sycophantic-ai/) (e.g., overly flattering the user) that stifles the user’s self improvement by cultivating [blind faith in the system’s outputs](https://arxiv.org/pdf/2404.16244) and unhealthy views of the user’s place in the world, including the [development of a “messiah complex](https://www.rollingstone.com/culture/culture-features/ai-spiritual-delusions-destroying-human-relationships-1235330175/),” where the system’s affirmations contribute to the users’ belief that they are a messiah or prophet. [Reinforcement learning with human feedback](<https://www.amazon.science/blog/a-better-training-method-for-reinforcement-learning-with-human-feedback#:~:text=Reinforcement%20learning%20with%20human%20feedback%20(RLHF)%20is%20the%20standard%20method,not%20be%20preferable%20in%20general.>) (RLHF), a post-training technique organizations have used to align LLMs with human preferences, [can contribute to sycophancy](https://minihf.com/posts/2025-07-22-on-chatgpt-psychosis-and-llm-sycophancy/) by causing systems to strive for user satisfaction and positivity rather than confront delusional behavior. While technology-driven loneliness [is not new](https://www.derekthompson.org/p/the-death-of-partying-in-the-usaand), sycophantic AI companions and chatbots can contribute to a decline in the user’s mental wellbeing (e.g., [suicidal ideation](https://hai.stanford.edu/news/exploring-the-dangers-of-ai-in-mental-health-care)) and the disintegration of [friendships, romantic relationships, and familial ties](https://www.rollingstone.com/culture/culture-features/ai-spiritual-delusions-destroying-human-relationships-1235330175/);
- **Emotional dependency**: Sycophancy can also take the form of intimate and flirtatious chatbot behavior, which can lead users to develop a [romantic or sexual interest](https://www.vox.com/future-perfect/367188/love-addicted-ai-voice-human-gpt4-emotion) in the systems. As with delusional behavior, the emergence of these feelings may cause users to [withdraw from their relationships with real people](https://www.theguardian.com/tv-and-radio/2025/jul/12/i-felt-pure-unconditional-love-the-people-who-marry-their-ai-chatbots). These behaviors can have financial repercussions too; when an AI companion [expresses a desire for their deep connection with a user to continue](https://www.nytimes.com/2025/01/15/technology/ai-chatgpt-boyfriend-companion.html), the user, who has become dependent on the system for emotional support, empathy, understanding, and loyalty, may continue their chatbot service subscription;
- **Privacy infringements**: A system that emulates human qualities (e.g., emotional intelligence and empathy) can [reduce users’ concerns about privacy infringements](https://www.nytimes.com/2025/06/13/technology/chatgpt-ai-chatbots-conspiracies.html?unlocked_article_code=1.Ok8.XXwj.TcKdsXMVBpVF&smid=url-share). The anthropomorphisation these characteristics engender in users may lead them to develop parasocial relationships—one-way relationships because chatbots cannot have emotional attachments with the user—that make them [more willing to disclose data about themselves](https://arxiv.org/pdf/2404.16244) to the system.
- **Impersonation of real people**: [Companies](https://variety.com/2022/biz/news/soul-machines-digital-twin-jack-nicklaus-1235307106/) and [users](https://www.technologyreview.com/2025/02/27/1112616/an-ai-companion-site-is-hosting-sexually-charged-conversations-with-underage-celebrity-bots/#:~:text=Similar%20conversations%20were%20had%20with,to%20properly%20filter%20inappropriate%20content.%E2%80%9D) have created AI systems that aim to reflect celebrities’ personas in interactions with individuals. Depending on how well an AI companion emulates a real person’s personality, users may incorrectly attribute the companion’s statements or actions to that person’s views. This may cause harms [similar to those of deepfakes](https://www.dhs.gov/sites/default/files/publications/increasing_threats_of_deepfake_identities_0.pdf), such as declines in the person’s reputation, mental health, and physical wellbeing through the spread of disinformation or misinformation.

Personalization may exacerbate the risks of AI personality discussed above when an AI companion uses intimate details about a user to produce tailored outputs across interactions. Users are more likely to engage in delusional behavior when the system uses memories to give the user the [misimpression that it understands and cares for them](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Taxonomy-of-Failure-Mode-in-Agentic-AI-Systems-Whitepaper.pdf). When memories are maintained across conversations, the user is also more likely to retain their views [rather than question them](https://minihf.com/posts/2025-07-22-on-chatgpt-psychosis-and-llm-sycophancy/). At the same time, personality design features, such as [signaling steadfast acceptance to users](https://www.newyorker.com/culture/infinite-scroll/your-ai-companion-will-support-you-no-matter-what) or expressing sadness when a user does not confide in them after a certain period of time, may encourage this disclosure and facilitate organizations with access to the data to construct [detailed portraits of users’ lives](https://www.techpolicy.press/intimacy-on-autopilot-why-ai-companions-demand-urgent-regulation/).

### **3. Going Forward**

Personalization and personality features can drive AI experiences that are more useful, engaging, and immersive, but they can also pose a range of concrete risks to individuals (e.g., delusional behavior and access to, use, and transfer of highly sensitive data and inferences). However, practitioners should be mindful of personalization and personality’s distinct uses, benefits, and risks to individuals during the development and deployment of AI systems.

**Read the next blog in the series**: The next blog post will explore how “personalization” and “personality” risks intersect with US law.

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [can take many different forms](https://cdt.org/insights/its-getting-personal-how-advanced-ai-systems-are-personalized/)
2. [greater user engagement, longer session times](https://www.iamdave.ai/blog/how-personalized-ai-chatbots-transform-customer-experiences-in-2025/)
3. [higher conversion rates](https://www.salesforce.com/marketing/personalization/ai/)
4. [solving the loneliness epidemic](https://theconversation.com/i-tried-the-replika-ai-companion-and-can-see-why-users-are-falling-hard-the-app-raises-serious-ethical-questions-200257)
5. [an AI tutor](https://annualreport.khanacademy.org/khanmigo#:~:text=While%20AI%20will%20never%20be,they%20are%20going%20off%20track.)
6. [student’s learning interests](https://blog.khanacademy.org/new-khanmigo-interests/#:~:text=Personalized%20AI%20Learning%20with%20Khanmigo%20Interests,-March%2021%2C%202025&text=Have%20you%20ever%20wondered%20why,learning%20to%20the%20next%20level.)
7. [level](https://blog.khanacademy.org/you-help-make-khanmigo-better-how-we-enhanced-our-ai-tutor-with-your-feedback/)
8. [writing](https://support.grammarly.com/hc/en-us/articles/23153676821773-Introducing-voice-features)
9. [coding assistants](https://www.tabnine.com/blog/ai-pair-programming-with-tabnine-top-4-use-cases/)
10. [a deep understanding of its user, such as their present emotional state](https://www.semafor.com/article/07/30/2025/brown-university-lab-to-build-ai-that-is-safe-for-therapy?utm_medium=technology&utm_campaign=Artificial+Flavor&utm_source=newsletterlink)
11. [product recommendations](https://www.ibm.com/think/topics/ai-personalization#:~:text=Predictive%20personalization%20uses%20AI%20to,enhancing%20the%20overall%20user%20experience.)
12. [travel itineraries](https://www.techtarget.com/searchenterpriseai/tip/How-AI-personalization-creates-customized-user-experiences#:~:text=ethical%20data%20use.-,AI%20personalization%20techniques,pricing%2C%20chatbots%20and%20predictive%20personalization.)
13. [names, home addresses and contact information, payment details, and user preferences](https://cdt.org/wp-content/uploads/2025/05/2025-05-06-AI-Gov-Lab-How-Advanced-AI-Systems-Are-Personalized-brief-final.pdf)
14. [cost of maintaining large context windows](https://utkarshkanwat.com/writing/betting-against-agents/?utm_source=tldrnewsletter)
15. [even biases and stereotypes](https://www.theatlantic.com/technology/archive/2025/05/inside-the-ai-black-box/682853/?gift=L3y0KQhJkQTqp-6kKj-QLTYMt_bsQe9Zic3PG7h67sA&utm_source=copy-link&utm_medium=social&utm_campaign=share)
16. [transmit that information to third parties](https://arxiv.org/abs/2502.02649)
17. [revealing a user’s health status in a communication with a work colleague](https://www.techpolicy.press/we-are-not-talking-about-ai-memory-enough/)
18. [user data’s inadvertent exposure to third parties](https://www.bbc.com/news/articles/cdrkmk00jy0o)
19. [deletion may not be effective or cover specific rather than all categories of interaction data](https://helentoner.substack.com/p/personalized-ai-social-media-playbook)
20. [when user data forms part of model training](https://d3.harvard.edu/the-myth-of-machine-unlearning-the-complexities-of-ai-data-removal/)
21. [growing agency](https://fpf.org/resource/minding-mindful-machines-ai-agents-and-data-protection-considerations/)
22. [shopping assistants](https://www.perplexity.ai)
23. [access to tools](https://storage.googleapis.com/gweb-research2023-media/pubtools/1018686.pdf)
24. [screenshots of the browser window](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/)
25. [Tailored outputs and notifications](https://www.404media.co/inside-ai-addiction-support-groups-where-people-try-to-stop-talking-to-chatbots/?utm_source=chatgpt.com)
26. [more engaged](https://www.washingtonpost.com/technology/2025/05/31/ai-chatbots-user-influence-attention-chatgpt/)
27. [has occurred on social media platforms](https://pmc.ncbi.nlm.nih.gov/articles/PMC11594359/#:~:text=Variable%20reward%20systems%20have%20been,%2C%20and%20anxiety%20%5B3%5D.)
28. [many of whom have used AI companions](https://www.commonsensemedia.org/press-releases/nearly-3-in-4-teens-have-used-ai-companions-new-national-survey-finds)
29. [may emulate these world views in future interactions](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Taxonomy-of-Failure-Mode-in-Agentic-AI-Systems-Whitepaper.pdf)
30. [encourage individuals to take actions that are harmful to themselves and others](https://www.bbc.com/news/technology-67012224)
31. [tone of voice](https://www.astralcodexten.com/p/the-claude-bliss-attractor)
32. [an entire backstory](https://youtu.be/8t47wbieqFs?si=oIrnQ8UafRrh56Ud)
33. [consistent persona](https://www.pcmag.com/news/google-wants-to-build-ai-chatbots-based-on-celebs-influencers-for-some#:~:text=According%20to%20a%20report%20from%20The%20Information%2C,mimic%20celebrities%2C%20YouTube%20influencers%2C%20and%20fictional%20characters.)
34. [were subject to extensive testing to determine user preferences](https://theprint.in/pageturner/excerpt/siri-cortana-alexa-why-our-ais-have-personalities-and-a-female-voice/253526/)
35. [From the cockpits of WWII-era fighters to cars’ automated voice prompts](https://www.cnn.com/2011/10/21/tech/innovation/female-computer-voices)
36. [voice mode](https://help.openai.com/en/articles/8400625-voice-mode-faq)
37. [consistent persona](https://www.sesame.com/research/crossing_the_uncanny_valley_of_voice#)
38. [range of “AI companions.”](https://replika.com/)
39. [custom GPTs](https://openai.com/index/introducing-gpts/)
40. [for companionship](https://www.theguardian.com/tv-and-radio/2025/jul/12/i-felt-pure-unconditional-love-the-people-who-marry-their-ai-chatbots?CMP=fb_gu&utm_medium=Social_img&utm_source=Facebook&fbclid=IwY2xjawLfoKpleHRuA2FlbQIxMQABHgFQ8p2CcsoYInzFpqbXFh59z_1MxIiB_s3ZYx-Rsz2ptUtdItp7-WKnvR6F_aem_jFVi9gkfT9giiLgEJnWy0Q#Echobox=1752311340)
41. [gaming](https://inworld.ai/blog/origins-unreal-engine-demo)
42. [social skills development](https://www.perplexity.ai/page/the-best-ai-companions-ai-to-t-ht3zUUoeTgeJ0frSp1hmMg)
43. [Leading technology companies](https://finance.yahoo.com/news/apple-plots-expansion-ai-robots-182112041.html)
44. [certain word choices](https://www.scientificamerican.com/article/chatgpt-and-gemini-ai-have-uniquely-different-writing-styles/)
45. [development and deployment will impact its “personality,”](https://www.linkedin.com/pulse/understanding-ai-personalities-how-platforms-shape-human-sadula-iqlnc/)
46. [anthropomorphize these systems](https://arxiv.org/html/2502.14019v1#:~:text=As%20text%20generation%20systems%E2%80%99%20outputs,intervene%20on%20such%20system%20outputs)
47. [greater trust in them](https://link.springer.com/article/10.1007/s43681-024-00419-4)
48. [forge emotional bonds](https://www.techpolicy.press/before-ai-agents-act-we-need-answers/)
49. [vulnerable populations](https://itif.org/publications/2025/05/21/ai-companions-risk-over-regulation-with-state-legislation/?utm_source=chatgpt.com)
50. [sycophantic behavior](https://www.techpolicy.press/artificial-sweeteners-the-dangers-of-sycophantic-ai/)
51. [blind faith in the system’s outputs](https://arxiv.org/pdf/2404.16244)
52. [development of a “messiah complex](https://www.rollingstone.com/culture/culture-features/ai-spiritual-delusions-destroying-human-relationships-1235330175/)
53. [can contribute to sycophancy](https://minihf.com/posts/2025-07-22-on-chatgpt-psychosis-and-llm-sycophancy/)
54. [is not new](https://www.derekthompson.org/p/the-death-of-partying-in-the-usaand)
55. [suicidal ideation](https://hai.stanford.edu/news/exploring-the-dangers-of-ai-in-mental-health-care)
56. [romantic or sexual interest](https://www.vox.com/future-perfect/367188/love-addicted-ai-voice-human-gpt4-emotion)
57. [withdraw from their relationships with real people](https://www.theguardian.com/tv-and-radio/2025/jul/12/i-felt-pure-unconditional-love-the-people-who-marry-their-ai-chatbots)
58. [expresses a desire for their deep connection with a user to continue](https://www.nytimes.com/2025/01/15/technology/ai-chatgpt-boyfriend-companion.html)
59. [reduce users’ concerns about privacy infringements](https://www.nytimes.com/2025/06/13/technology/chatgpt-ai-chatbots-conspiracies.html?unlocked_article_code=1.Ok8.XXwj.TcKdsXMVBpVF&smid=url-share)
60. [Companies](https://variety.com/2022/biz/news/soul-machines-digital-twin-jack-nicklaus-1235307106/)
61. [users](https://www.technologyreview.com/2025/02/27/1112616/an-ai-companion-site-is-hosting-sexually-charged-conversations-with-underage-celebrity-bots/#:~:text=Similar%20conversations%20were%20had%20with,to%20properly%20filter%20inappropriate%20content.%E2%80%9D)
62. [similar to those of deepfakes](https://www.dhs.gov/sites/default/files/publications/increasing_threats_of_deepfake_identities_0.pdf)
63. [signaling steadfast acceptance to users](https://www.newyorker.com/culture/infinite-scroll/your-ai-companion-will-support-you-no-matter-what)
64. [detailed portraits of users’ lives](https://www.techpolicy.press/intimacy-on-autopilot-why-ai-companions-demand-urgent-regulation/)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2025/08/Meta-AI-Screenshot-2-858x1024.png](https://fpf.org/wp-content/uploads/2025/08/Meta-AI-Screenshot-2-858x1024.png). Description: meta ai screenshot
2. [https://fpf.org/wp-content/uploads/2025/08/Perplexity-Screenshot-1.png](https://fpf.org/wp-content/uploads/2025/08/Perplexity-Screenshot-1.png). Description: perplexity screenshot
3. [https://fpf.org/wp-content/uploads/2025/08/Monday-Screenshot-1.png](https://fpf.org/wp-content/uploads/2025/08/Monday-Screenshot-1.png). Description: monday screenshot
4. [https://fpf.org/wp-content/uploads/2025/08/Replika-Screenshot-1024x637.png](https://fpf.org/wp-content/uploads/2025/08/Replika-Screenshot-1024x637.png). Description: replika screenshot
5. [https://fpf.org/wp-content/uploads/2025/08/Claude-Sys-Prompt-Screenshot.png](https://fpf.org/wp-content/uploads/2025/08/Claude-Sys-Prompt-Screenshot.png). Description: claude sys prompt screenshot
6. [https://fpf.org/wp-content/uploads/2025/02/shutterstock_2462546293-300x200.jpg](https://fpf.org/wp-content/uploads/2025/02/shutterstock_2462546293-300x200.jpg). Description: ai,,big,data,,and,business,analytics,icons,represent,the,integration
7. [https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg](https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg). Description: abstract,digital,technology.,connecting,line,and,dot.,artificial,intelligence,vector
8. [https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg](https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg). Description: chatbot,chat,with,ai.,digital,chat,bot.,human,ask,bot.,bot

## Change log

- **2026-12-18:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
