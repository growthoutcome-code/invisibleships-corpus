---
id: IS-EVD-2025-02-05-ANALYSIS-AI-AGENTS-RAISE-THE-DATA-PROTECTION-QUESTIONS-OF-LARGE-LANGUAGE-MODELS-AND-ADD-NEW-ONES
slug: 2025-02-05-analysis-ai-agents-raise-the-data-protection-questions-of-large-language-models-and-add-new-ones
title: "Evidence: AI agents raise the data protection questions of large language models and add new ones"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2025-02-05-ANALYSIS-AI-AGENTS-RAISE-THE-DATA-PROTECTION-QUESTIONS-OF-LARGE-LANGUAGE-MODELS-AND-ADD-NEW-ONES
news_file: news/IS_NEWS_2025-02-05-analysis-ai-agents-raise-the-data-protection-questions-of-large-language-models-and-add-new-ones.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/minding-mindful-machines-ai-agents-and-data-protection-considerations/
archived_url: 
captured: 2026-12-17T08:20:27Z
capture_status: captured
http_status: 200
article_author: "Chatbot"
published: 2025-02-05
public_domain: false
text_sha256: 9e9277fe12d6d6a0f0ebc0eb583dc7962743584320babb065aa6011fc5e40140
current_sha256: 9e9277fe12d6d6a0f0ebc0eb583dc7962743584320babb065aa6011fc5e40140
last_checked: 2026-12-17
raw_record: "Supabase news_snapshots, slug 2025-02-05-analysis-ai-agents-raise-the-data-protection-questions-of-large-language-models-and-add-new-ones, page SHA-256 2094b4dc610f89ca0fc28c91562744e7ffe3216080dc9dabbd8a10b2c2c3082b"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-17; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: AI agents raise the data protection questions of large language models and add new ones

**Captured 2026-12-17 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/minding-mindful-machines-ai-agents-and-data-protection-considerations/](https://fpf.org/blog/minding-mindful-machines-ai-agents-and-data-protection-considerations/).

- **Original:** [https://fpf.org/blog/minding-mindful-machines-ai-agents-and-data-protection-considerations/](https://fpf.org/blog/minding-mindful-machines-ai-agents-and-data-protection-considerations/)
- **Written by:** Chatbot
- **Published (as stated by the source):** 2025-02-05
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2025-02-05-analysis-ai-agents-raise-the-data-protection-questions-of-large-language-models-and-add-new-ones.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `9e9277fe12d6d6a0f0ebc0eb583dc7962743584320babb065aa6011fc5e40140`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `2094b4dc610f89ca0fc28c91562744e7ffe3216080dc9dabbd8a10b2c2c3082b`).

## Captured text

# Minding Mindful Machines: AI Agents and Data Protection Considerations

*Thank you for the contributions of Rob van Eijk, Marlene Smith, and Katy Wills*

We are now in 2025, the year of AI agents. In the last few weeks, leading large language model (LLM) developers (including [OpenAI](https://openai.com/index/introducing-operator/), [Google](https://deepmind.google/technologies/project-mariner/), [Anthropic](https://www.anthropic.com/news/3-5-models-and-computer-use)) have released early versions of technologies described as “AI agents.” Unlike earlier automated systems and even LLMs, these systems go beyond previous technology by having autonomy over how to achieve complex, multi-step tasks, such as navigating on a user’s web browser to take actions on their behalf. This could enable a wide range of useful or time-saving tasks, from making restaurant reservations and resolving customer service issues to coding complex systems. However, AI agents also raise greater and novel data protection risks related to the collection and processing of personal data. Their technical characteristics could also present challenges, such as those around safety testing and human oversight, for organizations seeking to develop or deploy AI agents.

This analysis unpacks the defining characteristics of the newest AI agents and identifies some of the data protection considerations that practitioners should be mindful of when designing and deploying these systems. Specifically:

- While agents are not new, emerging definitions across industries describe them as AI systems that are capable of completing more complex, multi-step tasks, and exhibit greater autonomy over how to achieve these goals, such as shopping online and making hotel reservations.
- Advanced AI agents raise many of the same data protection questions raised by LLMs, such as challenges related to the collection and processing of personal data for model training, operationalizing data subject rights, and ensuring adequate explainability.
- In addition, the unique design elements and characteristics of the latest agents may exacerbate or raise novel data protection compliance challenges around the collection and disclosure of personal data, security vulnerabilities, the accuracy of outputs, barriers to alignment, and explainability and human oversight.

**What are AI Agents?**

The concept of “AI Agents” or “Agentic AI” arose [as early as the 1950s](https://eightgen.ai/evolution-of-ai-agents-the-beginning-part-1/) and has many meanings in technical and policy literature. In the broadest sense, for example, it can include systems that rely on [fixed rules and logic](https://fpf.org/wp-content/uploads/2024/05/FPF-AIEcosystem-Report-Jun23-R4-Digital_fixed.pdf) to produce consistent and predictable outcomes on a person’s behalf, such as email auto-replies or privacy preferences.

More recently, however, the technologies that [several companies](https://techcrunch.com/2025/01/23/openai-launches-operator-an-ai-agent-that-performs-tasks-autonomously/) have unveiled are AI systems, typically enabled by advances in LLMs and machine and deep learning techniques, that are capable of completing [complex, multi-step tasks, and exhibit greater autonomy over how to achieve these goals](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/ethics-of-advanced-ai-assistants/the-ethics-of-advanced-ai-assistants-2024-i.pdf).

Advances in AI research, particularly around [machine and deep learning techniques](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf) and the advent of [LLMs](https://scet.berkeley.edu/the-next-next-big-thing-agentic-ais-opportunities-and-risks/#:~:text=Agentic%20AI%20risks%20can%20manifest,unpredictably%20or%20take%20irreversible%20actions.), have enabled organizations to develop agents that can tackle novel use cases, such as [purchasing retail goods](https://techcrunch.com/2024/12/02/the-race-is-on-to-make-ai-agents-do-your-online-shopping-for-you/?utm_source=tldrai) and [recommending and executing transactions](https://blogs.nvidia.com/blog/what-is-agentic-ai/). From finance to hospitality, these technologies could help individuals, businesses, and governments save time they would otherwise dedicate to completing tedious or monotonous tasks.

Companies, civil society, and academia have defined the latest iteration of AI agents, examples of which are provided in the table below:

| **Source** | **Definition** | 
| “ [Building effective agents](https://www.anthropic.com/research/building-effective-agents),” Dec. 19, 2024, Erik Schluntz and Barry Zhang, Anthropic | “\[S\]ystems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks.” | 
| “ [Navigating the AI Frontier: A Primer on the Evolution and Impact of AI Agents](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf),” Dec. 2024, Larsen et al., World Economic Forum and Capgemini | “\[A\]n entity that senses percepts (sound, text, image, pressure etc.) using sensors and responds (using effectors) to its environment. AI agents generally have the autonomy (defined as the ability to operate independently and make decisions without constant human intervention) and authority (defined as the granted permissions and access rights to perform specific actions within defined boundaries) to take actions to achieve a set of specified goals, thereby modifying their environment.” | 
| “ [Visibility into AI Agents](https://dl.acm.org/doi/pdf/10.1145/3630106.3658948),” Chan et al., ACM FAccT ’24, June 3–6, 2024, Rio de Janeiro, Brazil | “AI agents \[are\] systems capable of pursuing complex goals with limited supervision,” having “greater autonomy, access to external tools or services, and an increased ability to reliably adapt, plan, and act open-endedly over long time-horizons to achieve goals.” | 
| “ [Agents](https://www.kaggle.com/whitepaper-agents),” Sept. 2024, Julia Wiesinger, Patrick Marlow, and Vladimir Vuskovic, Google | “\[A\] Generative AI agent can be defined as an application that attempts to achieve a goal by observing the world and acting upon it using the tools that it has at its disposal. Agents are autonomous and can act independently of human intervention, especially when provided with proper goals or objectives they are meant to achieve. Agentscan also be proactive in their approach to reaching their goals. Even in the absence ofexplicit instruction sets from a human, an agent can reason about what it should do next to achieve its ultimate goal.” | 
| “ [Regulating advanced artificial agents](http://aima.cs.berkeley.edu/~russell/papers/science24-LTPA.pdf),” Apr. 5, 2024, Cohen et al., Science | Defining long-term planning agents as “an algorithm designed to produce plans, and to prefer plan A to plan B, when it expects that plan A is more conducive to a given goal over a long time horizon.” | 
| “ [What are AI agents?](https://www.ibm.com/think/topics/ai-agents),” July 3, 2024, Anna Gutowska, IBM | “An artificial intelligence (AI) agent refers to a system or program that is capable of autonomously performing tasks on behalf of a user or another system by designing its workflow and utilizing available tools. | 

Table 1. Definitions of “AI agents”

These definitions highlight common characteristics of new AI agents, including:

- ***Autonomy and adaptability***: [Users generally provide an agent with the task they want it to achieve](https://huyenchip.com/2025/01/07/agents.html), but neither they nor the agent’s designers [specify how to accomplish the task](https://substack.com/@careylening/p-153607371), leaving those decisions to the agent. For example, upon being instructed by a business to project the sales revenue of its flagship product for the next six months, the agent may decide that it needs sales figures from the last two years and use certain tools (e.g., a text retriever) to obtain these details. If it cannot find these figures or if they contain errors, it may determine that the next step is to seek information from other documentation. Agentic systems may incorporate [human review and approval](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/?utm_source=tldrai) over some or all decisions.

- ***Planning, task assignment, and orchestration to solve complex, multi-step problems***: An AI agent may make use of additional [components](https://scet.berkeley.edu/the-next-next-big-thing-agentic-ais-opportunities-and-risks/#:~:text=Agentic%20AI%20risks%20can%20manifest,unpredictably%20or%20take%20irreversible%20actions.), such as [sensing](https://www.ibm.com/think/topics/ai-agents), [decision-making](https://www.ibm.com/think/topics/ai-agents), [planning](https://huggingface.co/spaces/microsoft/MageBench-Leaderboard?utm_source=tldrai), [learning](https://scet.berkeley.edu/the-next-next-big-thing-agentic-ais-opportunities-and-risks/#:~:text=Agentic%20AI%20risks%20can%20manifest,unpredictably%20or%20take%20irreversible%20actions.), and [memory](https://9to5google.com/2024/10/26/google-jarvis-agent-chrome/?utm_source=tldrai). In time, these systems may become more complicated with the development of [multi-agent systems](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf) that feature a group of agents collaborating with one another to solve challenging tasks, such as [diagnosing and devising treatments for rare medical conditions](https://www.nature.com/articles/s42256-024-00944-1).

These characteristics enable advanced agents to achieve goals that are [beyond the capabilities of other AI models and systems](https://natlawreview.com/article/next-generation-ai-here-come-agents). However, they also raise questions for practitioners about the data protection issues organizations may encounter when developing or deploying these technologies.

**Emerging Privacy and Data Protection Issues with Agentic AI**

While the latest AI agents may raise similar risks to consequential decision-making and LLMs, they can also exacerbate or pose novel privacy and data protection considerations. The economic and social impact of AI agents is a topic of heated debate and significant financial investment, but there has been less attention on the potential impact of agents on privacy and data protection. In order to effectuate tasks and decision making with autonomy, especially for consumer-facing tools and services, AI agents will need access to data and systems. In fact, much like human assistants, AI agents may be at their most valuable when they are able to assist with tasks that involve highly sensitive data (e.g., managing a person’s email, calendar, or financial portfolio, or assisting with healthcare decision-making).

As a result, many of the same risks relating to consequential decision-making and LLMs (or to machine learning generally) are likely to be present in the context of agents with greater autonomy and access to data. For example, like some LLMs, some AI agents [transmit data to the cloud](https://9to5google.com/2024/10/26/google-jarvis-agent-chrome/) due to the computing requirements of the most powerful models, which may expose the data to unauthorized third parties (e.g., the [recent](https://www.surf.nl/files/2024-12/20241218-dpia-microsoft-365-copilot.pdf) Data protection impact assessment on the processing of personal data with Microsoft 365 Copilot for Education). As with chatbots that use LLMs, AI agents with anthropomorphic qualities may be able to [steer individuals towards or away from conducting certain actions](https://www.nytimes.com/2025/01/15/technology/ai-chatgpt-boyfriend-companion.html) against the user’s best interest. Other examples of cross-cutting data protection issues include challenges related to having a [lawful basis for model training](https://fpf.org/blog/how-data-protection-authorities-are-de-facto-regulating-generative-ai/), [operationalizing data subject rights](https://www.dorsey.com/newsresources/publications/client-alerts/2025/1/launching-agentic-ai), and ensuring adequate explainability. These legal and policy issues for LLMs, which are the subject of ongoing debate and [legal guidance](https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf), are only heightened in the context of agentic systems with enhanced capabilities.

In addition, more recent AI agents may present some novel privacy implications or exacerbate data protection issues that go beyond those associated with LLMs.

***Data collection and disclosure considerations***: The latest AI agents may need to capture [data about a person and their environment](https://www.semafor.com/article/12/20/2024/mobile-pioneers-say-theyll-make-agentic-ai-a-reality), including [sensitive information](https://www.luizasnewsletter.com/p/legal-challenges-of-ai-agents), in order to power different use cases. As with LLMs, the collection of personal data by agents will often trigger the need for having a lawful ground in place for such processing. When the personal data collected is sensitive, additional requirements for lawfully processing them often apply too. While current LLM-based systems may train and operate using personal data, [they lack the tools](https://www.kaggle.com/whitepaper-agents) (e.g., application programming interfaces, data stores, and extensions) to access external systems and data. The latest AI agents [may be equipped with these tools](https://venturebeat.com/ai/google-maps-the-future-of-ai-agents-five-lessons-for-businesses/), which could enable them to obtain real-time information about individuals. For example, some agents may take [screenshots of a user’s browser window](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/) in order to populate a virtual shopping cart, from which intimate details about a person’s life could be inferred. As the number of individuals using AI agents and its use cases grow, so too could [AI agents’ access to personal data](https://fpf.org/blog/what-to-expect-in-global-privacy-in-2025/). For example, AI agents may collect many types of granular telemetry data as part of their operations (e.g., user interaction data, action logs, and performance metrics). Increasingly complex agents [may collect large quantities of telemetry information](https://www.akira.ai/blog/langsmith-and-agentops-with-ai-agents#:~:text=Telemetry%20Data:%20It%20records%20fairly,interactions%20and%20overall%20performance%20better.), which [may qualify as personal data](https://www.edpb.europa.eu/system/files/2023-01/edpb_20230118_cef_cloud-basedservices_publicsector_en.pdf) under data privacy legal regimes.

***Security vulnerabilities***: Advanced AI agents’ design features and characteristics may make them susceptible to new kinds of security threats. Adversarial attacks on LLMs, such as the use of [prompt injection attacks](https://www.ibm.com/think/topics/prompt-injection) to get these models to reveal sensitive information (e.g., credit card information), [can impact AI agents too](https://www.thedailyupside.com/technology/artificial-intelligence/nvidia-anthropic-refuel-the-ai-hype-train/). Besides causing an agent to reveal sensitive information without permission, prompt injection attacks can also [override the system developer’s safety instructions](https://www.theverge.com/2024/7/19/24201414/openai-chatgpt-gpt-4o-prompt-injection-instruction-hierarchy). While prompt injection is not a threat unique to the latest AI agents, new kinds of injection attacks could take advantage of the way agents work to perpetuate harm, such as [installing malware or redirecting them to deceptive websites](https://arxiv.org/abs/2411.02391).

***Accuracy of outputs***: Hallucinations, compounding errors, and unpredictable behavior may impact the accuracy of an agents’ outputs. [LLM hallucinations](https://fpf.org/wp-content/uploads/2024/05/FPF-AIEcosystem-Report-Jun23-R4-Digital_fixed.pdf)—the making up of factually untrue information that looks correct—may affect the [accuracy of an agent’s outputs](https://arstechnica.com/ai/2025/01/amazon-must-solve-hallucination-problem-before-launching-ai-enabled-alexa/). These hallucinations are closely tied to the “temperature” parameter that controls randomness in the model’s attention mechanism: higher temperatures increase creativity and the risk of hallucinations, while lower temperatures reduce hallucinations but may limit the agent’s adaptability. However, errors that affect agent outputs may have different implications for individuals, such as misrepresenting a user’s characteristics and preferences when it fills out a consequential form. In addition to hallucinations, the latest AI agents may experience compounding errors, which could occur while the systems perform a sequence of actions to complete a task (e.g., managing a customer’s account). [Compounding errors](https://openai.com/index/practices-for-governing-agentic-ai-systems/) is the phenomenon where the agent’s accuracy decreases the more steps a task takes. For example, an AI agent creating a travel experience may experience an error while making a one-day hotel booking, which cascades into misaligned restaurant reservations and museum tickets. This holds true even [when the model’s accuracy is high](https://huyenchip.com/2025/01/07/agents.html). Some AI agents may act in unpredictable ways due to dynamic operational environments and agents’ [non-deterministic nature](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf)—producing probabilistic outcomes, adapting to new situations, learning from data, and exhibiting complex decision-making—leading to malfunctions that affect output accuracy. These accuracy issues may be challenging to redress through [risk management testing and assessments](https://fpf.org/wp-content/uploads/2025/04/FPF_AI_Governance_Behind_the_Scenes_Digital_-_2025_Update.pdf) and exacerbated when [different AI agents interact with each other](https://natlawreview.com/article/next-generation-ai-here-come-agents).

***Barriers to “alignment”***: Some AI agents may pursue tasks in ways that conflict with human interests and values, including data protection considerations. [AI alignment](https://fpf.org/wp-content/uploads/2023/07/FPF-AIEcosystem-Report-Jun23-R4-Digital.pdf) refers to designing AI models and systems to pursue a designer’s goals, such as prioritizing human well-being and conforming to ethical values. Misalignment problems are [not new to AI](https://link.springer.com/article/10.1007/s11229-023-04367-0), but continued technological advances with agents may make it challenging for organizations [to achieve alignment](http://aima.cs.berkeley.edu/~russell/papers/science24-LTPA.pdf) through safeguards and safety testing. LLMs can fake alignment by [strategically mimicking training objectives to avoid undergoing behavioral modifications](https://arxiv.org/pdf/2412.14093). These challenges have data protection implications for the latest AI agents. For example, an agent may decide that it needs to access or share sensitive personal data in order to complete a task. Such behavior could [implicate an individual’s data protection interest in having control over their data](https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf) when personal data is processed during deployment. Practitioners must be mindful of the need for safeguards to constrain this behavior, although research into model alignment [has focused more on safety issues](https://arxiv.org/pdf/2310.07298) rather than privacy.

***Explainability and human oversight challenges***: Explainability barriers arise when users cannot understand an agent’s decisions, even if these decisions are correct. Users and developers may encounter difficulties in understanding how some AI agents reach decisions due to their complex processes. The [black box problem](https://fpf.org/wp-content/uploads/2018/11/Curriculum-3_DDF-1_Beyond-Explainability.pdf), or the challenge of understanding how an AI model or system makes decisions, is not unique to agents. However, the [speed and complexity of AI agents’ decision-making processes](https://natlawreview.com/article/next-generation-ai-here-come-agents) may create heightened roadblocks to realizing meaningful explainability and human oversight. AI agents utilizing language models [can provide some of their reasoning in natural language](https://openai.com/index/practices-for-governing-agentic-ai-systems/), but these “chain-of-thought” insights are becoming more complicated and are not always indicative of the agent’s actual reasoning. These challenges may make it more difficult to reliably interrogate agents’ decision-making processes and manage risks.

**Looking Ahead**

Recent advances in AI agents could expand the utility of these technologies across the private and public sectors, but they also raise many data protection considerations. While practitioners may be aware of some of these considerations due to the relationship between LLMs and the latest AI agents, the unique design elements and characteristics of these agents may exacerbate or raise new compliance challenges. For example, an agent may manage privacy settings (e.g., accepting cookies so that it can continue working on a task) as part of its operations, although companies [can establish safeguards to address this risk](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/?utm_source=tldrai). In closing, practitioners should remain abreast of technological advances that expand AI agents’ capabilities, use cases, and contexts where they can operate, as these may raise novel data protection issues.

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [OpenAI](https://openai.com/index/introducing-operator/)
2. [Google](https://deepmind.google/technologies/project-mariner/)
3. [Anthropic](https://www.anthropic.com/news/3-5-models-and-computer-use)
4. [as early as the 1950s](https://eightgen.ai/evolution-of-ai-agents-the-beginning-part-1/)
5. [fixed rules and logic](https://fpf.org/wp-content/uploads/2024/05/FPF-AIEcosystem-Report-Jun23-R4-Digital_fixed.pdf)
6. [several companies](https://techcrunch.com/2025/01/23/openai-launches-operator-an-ai-agent-that-performs-tasks-autonomously/)
7. [complex, multi-step tasks, and exhibit greater autonomy over how to achieve these goals](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/ethics-of-advanced-ai-assistants/the-ethics-of-advanced-ai-assistants-2024-i.pdf)
8. [machine and deep learning techniques](https://reports.weforum.org/docs/WEF_Navigating_the_AI_Frontier_2024.pdf)
9. [LLMs](https://scet.berkeley.edu/the-next-next-big-thing-agentic-ais-opportunities-and-risks/#:~:text=Agentic%20AI%20risks%20can%20manifest,unpredictably%20or%20take%20irreversible%20actions.)
10. [purchasing retail goods](https://techcrunch.com/2024/12/02/the-race-is-on-to-make-ai-agents-do-your-online-shopping-for-you/?utm_source=tldrai)
11. [recommending and executing transactions](https://blogs.nvidia.com/blog/what-is-agentic-ai/)
12. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
13. [A\]n entity that senses percepts (sound, text, image, pressure etc.) using sensors and responds (using effectors) to its environment. AI agents generally have the autonomy (defined as the ability to operate independently and make decisions without constant human intervention) and authority (defined as the granted permissions and access rights to perform specific actions within defined boundaries) to take actions to achieve a set of specified goals, thereby modifying their environment.” | 
| “ [Visibility into AI Agents](https://dl.acm.org/doi/pdf/10.1145/3630106.3658948)
14. [are\] systems capable of pursuing complex goals with limited supervision,” having “greater autonomy, access to external tools or services, and an increased ability to reliably adapt, plan, and act open-endedly over long time-horizons to achieve goals.” | 
| “ [Agents](https://www.kaggle.com/whitepaper-agents)
15. [A\] Generative AI agent can be defined as an application that attempts to achieve a goal by observing the world and acting upon it using the tools that it has at its disposal. Agents are autonomous and can act independently of human intervention, especially when provided with proper goals or objectives they are meant to achieve. Agentscan also be proactive in their approach to reaching their goals. Even in the absence ofexplicit instruction sets from a human, an agent can reason about what it should do next to achieve its ultimate goal.” | 
| “ [Regulating advanced artificial agents](http://aima.cs.berkeley.edu/~russell/papers/science24-LTPA.pdf)
16. [What are AI agents?](https://www.ibm.com/think/topics/ai-agents)
17. [Users generally provide an agent with the task they want it to achieve](https://huyenchip.com/2025/01/07/agents.html)
18. [specify how to accomplish the task](https://substack.com/@careylening/p-153607371)
19. [human review and approval](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/?utm_source=tldrai)
20. [planning](https://huggingface.co/spaces/microsoft/MageBench-Leaderboard?utm_source=tldrai)
21. [memory](https://9to5google.com/2024/10/26/google-jarvis-agent-chrome/?utm_source=tldrai)
22. [diagnosing and devising treatments for rare medical conditions](https://www.nature.com/articles/s42256-024-00944-1)
23. [beyond the capabilities of other AI models and systems](https://natlawreview.com/article/next-generation-ai-here-come-agents)
24. [transmit data to the cloud](https://9to5google.com/2024/10/26/google-jarvis-agent-chrome/)
25. [recent](https://www.surf.nl/files/2024-12/20241218-dpia-microsoft-365-copilot.pdf)
26. [steer individuals towards or away from conducting certain actions](https://www.nytimes.com/2025/01/15/technology/ai-chatgpt-boyfriend-companion.html)
27. [lawful basis for model training](https://fpf.org/blog/how-data-protection-authorities-are-de-facto-regulating-generative-ai/)
28. [operationalizing data subject rights](https://www.dorsey.com/newsresources/publications/client-alerts/2025/1/launching-agentic-ai)
29. [legal guidance](https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf)
30. [data about a person and their environment](https://www.semafor.com/article/12/20/2024/mobile-pioneers-say-theyll-make-agentic-ai-a-reality)
31. [sensitive information](https://www.luizasnewsletter.com/p/legal-challenges-of-ai-agents)
32. [may be equipped with these tools](https://venturebeat.com/ai/google-maps-the-future-of-ai-agents-five-lessons-for-businesses/)
33. [screenshots of a user’s browser window](https://techcrunch.com/2024/12/11/google-unveils-project-mariner-ai-agents-to-use-the-web-for-you/)
34. [AI agents’ access to personal data](https://fpf.org/blog/what-to-expect-in-global-privacy-in-2025/)
35. [may collect large quantities of telemetry information](https://www.akira.ai/blog/langsmith-and-agentops-with-ai-agents#:~:text=Telemetry%20Data:%20It%20records%20fairly,interactions%20and%20overall%20performance%20better.)
36. [may qualify as personal data](https://www.edpb.europa.eu/system/files/2023-01/edpb_20230118_cef_cloud-basedservices_publicsector_en.pdf)
37. [prompt injection attacks](https://www.ibm.com/think/topics/prompt-injection)
38. [can impact AI agents too](https://www.thedailyupside.com/technology/artificial-intelligence/nvidia-anthropic-refuel-the-ai-hype-train/)
39. [override the system developer’s safety instructions](https://www.theverge.com/2024/7/19/24201414/openai-chatgpt-gpt-4o-prompt-injection-instruction-hierarchy)
40. [installing malware or redirecting them to deceptive websites](https://arxiv.org/abs/2411.02391)
41. [accuracy of an agent’s outputs](https://arstechnica.com/ai/2025/01/amazon-must-solve-hallucination-problem-before-launching-ai-enabled-alexa/)
42. [Compounding errors](https://openai.com/index/practices-for-governing-agentic-ai-systems/)
43. [risk management testing and assessments](https://fpf.org/wp-content/uploads/2025/04/FPF_AI_Governance_Behind_the_Scenes_Digital_-_2025_Update.pdf)
44. [AI alignment](https://fpf.org/wp-content/uploads/2023/07/FPF-AIEcosystem-Report-Jun23-R4-Digital.pdf)
45. [not new to AI](https://link.springer.com/article/10.1007/s11229-023-04367-0)
46. [strategically mimicking training objectives to avoid undergoing behavioral modifications](https://arxiv.org/pdf/2412.14093)
47. [has focused more on safety issues](https://arxiv.org/pdf/2310.07298)
48. [black box problem](https://fpf.org/wp-content/uploads/2018/11/Curriculum-3_DDF-1_Beyond-Explainability.pdf)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg](https://fpf.org/wp-content/uploads/2026/01/shutterstock_2277764989-300x212.jpg). Description: chatbot,chat,with,ai.,digital,chat,bot.,human,ask,bot.,bot
2. [https://fpf.org/wp-content/uploads/2025/09/shutterstock_2300417929-300x150.jpg](https://fpf.org/wp-content/uploads/2025/09/shutterstock_2300417929-300x150.jpg). Description: big,data,analysis,with,ai,technology,for,business,analytics.,insights
3. [https://fpf.org/wp-content/uploads/2025/09/shutterstock_2259314133-300x150.jpg](https://fpf.org/wp-content/uploads/2025/09/shutterstock_2259314133-300x150.jpg). Description: abstract,wave,shape,on,a,low polygonal,triangular,background,for,design

## Change log

- **2026-12-17:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
