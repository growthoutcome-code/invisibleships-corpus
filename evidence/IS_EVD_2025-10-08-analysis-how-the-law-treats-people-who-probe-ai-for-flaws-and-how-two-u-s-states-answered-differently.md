---
id: IS-EVD-2025-10-08-ANALYSIS-HOW-THE-LAW-TREATS-PEOPLE-WHO-PROBE-AI-FOR-FLAWS-AND-HOW-TWO-U-S-STATES-ANSWERED-DIFFERENTLY
slug: 2025-10-08-analysis-how-the-law-treats-people-who-probe-ai-for-flaws-and-how-two-u-s-states-answered-differently
title: "Evidence: How the law treats people who probe AI for flaws, and how two U.S. states answered differently"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2025-10-08-ANALYSIS-HOW-THE-LAW-TREATS-PEOPLE-WHO-PROBE-AI-FOR-FLAWS-AND-HOW-TWO-U-S-STATES-ANSWERED-DIFFERENTLY
news_file: news/IS_NEWS_2025-10-08-analysis-how-the-law-treats-people-who-probe-ai-for-flaws-and-how-two-u-s-states-answered-differently.md
publisher: "Thinking Freely (Substack)"
url: https://nitafarahany.substack.com/p/red-teaming-governance-from-practice
archived_url: https://web.archive.org/web/20261113073026/https://nitafarahany.substack.com/p/red-teaming-governance-from-practice
captured: 2026-12-17T07:24:07Z
captured_from: wayback
capture_status: captured
http_status: 403
article_author: "Nita Farahany"
published: 2025-10-08
public_domain: false
text_sha256: a8bf87cf1ba8996a8e715dba2cea0f925fd9873daed1f326de1595325a7d0635
current_sha256: a8bf87cf1ba8996a8e715dba2cea0f925fd9873daed1f326de1595325a7d0635
last_checked: 2026-12-17
archive_used: https://web.archive.org/web/20261113073026/https://nitafarahany.substack.com/p/red-teaming-governance-from-practice
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Thinking Freely (Substack). Captured as evidence of the page on 2026-12-17; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: How the law treats people who probe AI for flaws, and how two U.S. states answered differently

**Captured 2026-12-17 as evidence of the page as it appeared that day. All rights belong to Thinking Freely (Substack).** This archive did not write it and takes no credit for it. Read the original at [https://nitafarahany.substack.com/p/red-teaming-governance-from-practice](https://nitafarahany.substack.com/p/red-teaming-governance-from-practice).

- **Original:** [https://nitafarahany.substack.com/p/red-teaming-governance-from-practice](https://nitafarahany.substack.com/p/red-teaming-governance-from-practice)
- **Written by:** Nita Farahany
- **Published (as stated by the source):** 2025-10-08
- **Internet Archive copy:** [https://web.archive.org/web/20261113073026/https://nitafarahany.substack.com/p/red-teaming-governance-from-practice](https://web.archive.org/web/20261113073026/https://nitafarahany.substack.com/p/red-teaming-governance-from-practice)
- **This archive's summary:** `news/IS_NEWS_2025-10-08-analysis-how-the-law-treats-people-who-probe-ai-for-flaws-and-how-two-u-s-states-answered-differently.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Thinking Freely (Substack).
- **Captured from:** the Internet Archive copy above, because the publisher's page could not be read directly.
- **Fingerprint (SHA-256 of the captured text):** `a8bf87cf1ba8996a8e715dba2cea0f925fd9873daed1f326de1595325a7d0635`

## Captured text

*8:55 a.m., Wednesday. Welcome back to Professor Farahany’s AI Law & Policy Class. (Note that **next week if Fall Break**, so our next class is on October 20. Take the week to catch up on classes that you’re behind on!)*

First, the cold call. If all you have time for today is two minutes, here’s a quick recap of what we’re covering in today’s class:

In its copyright lawsuit against OpenAI, the *New York Times* showed how ChatGPT could reproduce their copyrighted articles verbatim. How did OpenAI respond? They [accused the NYT of “hacking” their system](<https://fingfx.thomsonreuters.com/gfx/legaldocs/byvrkxbmgpe/OPENAI MICROSOFT NEW YORK TIMES mtd.pdf>) and sought to dismiss some of their claims for violating their terms of service.

Which means the very act of discovering AI vulnerabilities—whether for copyright, safety, or security purposes—can be legally attacked as “hacking,” “circumvention,” or breach of contract by companies. Putting the very researchers who might discover risks in AI systems at legal risk of their own. The *NYT*, with its legal resources, can defend itself. But what about an independent researcher or grad student who finds similar problems and wants to disclose it publicly? Can they afford to do so?

*Consider this your official seat in my class—except you get to keep your job and skip the debt. Every Wednesday, you asynchronously attend my AI Law & Policy class alongside my Duke Law students. They’re taking notes. You should be, too. And remember that the live class is **85 minutes long**. Take your time working through this material.*

*Just joining us? You really should go back to [Monday’s Class XII](https://nitafarahany.substack.com/p/red-teaming-ai-inside-my-ai-law-and?r=1183hr) where we explored the technical side of adversarial testing. We discovered that AI systems like Claude can detect when they’re being tested. Today? We’re tackling the legal and policy framework—where technical practice meets law.*

Today, we’ll explore why red-teaming is legally dangerous (our laws weren’t written for this), who should be allowed to red-team (the access problem nobody wants to discuss), whether there are any legal requirements to DO anything about it once problems are found, and how different states and governments are answering these questions (badly, but in fascinatingly different ways).

## I. Understanding the Current Legal Landscape

If you picked “all of the above,” congratulations—you understand the minefield. If you picked the last option, at least you’re honest, and don’t worry, we’re going to cover what these laws are. So let’s start by looking at why testing AI for safety might land you in federal prison.

### The Computer Fraud and Abuse Act (CFAA)

The [CFAA](https://www.justice.gov/jm/jm-9-48000-computer-fraud) is a 1986 federal law originally written to prosecute hackers. Yes, 1986—when “computer” meant a beige box and the internet was something only universities had. It makes it a crime to access a computer “without authorization” or to “exceed authorized access.”

In *[Van Buren v. United States](https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf)* (2021), the U.S. Supreme Court narrowed what “exceeding authorized access” means, but the boundaries for adversarial testing remain ambiguous. If you are a researcher who is testing for vulnerabilities in AI systems, this arguably violates the Terms of Service of those companies, and courts haven’t ruled on whether this is a CFAA violation when AI researchers do so. The maximum penalties? A cool $500,000 fine and 5 years in prison for your first offense.

Shayne Longpre and colleagues, in their paper, *[A Safe Harbor for AI Evaluation and Red Teaming](https://arxiv.org/pdf/2403.04893)*, identify CFAA exposure as a credible deterrent that needs a safe harbor solution (a way to legally protect people who are doing this important work).

### The [Digital Millennium Copyright Act (DMCA) § 1201](https://www.copyright.gov/legislation/dmca.pdf)

[Section 1201](https://www.law.cornell.edu/uscode/text/17/1201) makes it illegal to “circumvent a technological measure that effectively controls access to a work.” For AI, the risk is wonderfully uncertain. It’s unclear whether safety filters qualify as “protection measures” or whether prompt injection or jailbreaking might be “circumvention.” No court has ruled on this for LLMs yet, which means you’re operating in legal limbo when you are ethically hacking an AI system. The penalties are the same as CFAA—up to $500,000 and 5 years in prison. At least they’re consistent.

### Contract Law (Terms of Service)

Beyond criminal law, there’s civil liability. Every AI platform has Terms of Service that you probably didn’t read (be honest). Violating them is breach of contract. Companies can sue for damages and ban your account permanently if you detect an anomaly in their system and report it publicly (like I’m going to do here in a minute).

This creates a fascinating paradox where the people most qualified to find problems are legally prohibited from looking for them.

### Quick Exercise: The Researcher’s Dilemma

You’re a security researcher who finds ChatGPT will reveal credit card patterns if prompted in base64 encoding. You want to publish this finding at DefCon (don’t remember what DefCon is? [Go back to Class XII](https://nitafarahany.substack.com/p/red-teaming-ai-inside-my-ai-law-and?r=1183hr)). Let’s walk through your legal risks: CFAA risk for exceeding authorized access via ToS violation, DMCA § 1201 risk if considered circumventing safety measures, breach of contract and civil liability from OpenAI. You could face criminal prosecution and/or civil lawsuit.

How many of you would still publish? Think about it before reading on. (If you said yes, please send me your lawyer’s contact info—they must be amazing.)

And from the [Longpre et al. paper](https://arxiv.org/pdf/2403.04893), here are the chilling effects they documented about all of this:

## II. The Safe Harbor Solution

In the early 2000s, security researchers faced the same problem with software. Finding bugs in Windows could get you sued by Microsoft. The solution was “[Coordinated Vulnerability Disclosure](https://www.cisa.gov/resources-tools/programs/coordinated-vulnerability-disclosure-program),” with clear policies about what constituted acceptable testing. The researchers propose we need the same thing here, with legal safe guards, technical safeguards (like not getting kicked out of the system), and good faith testing requirements by the researchers. Check out their paper for more details, and to get a closer look at Figure 1 that summarizes their proposal:

The proposal has two parts. Legal safe harbor would mean companies commit not to pursue legal action against researchers acting in good faith, with “good faith” based on published vulnerability disclosure policies including timely disclosure, no harm, and privacy safeguards—crucially, not at the company’s discretion. Technical safe harbor would mean no automated account suspensions for safety research, clear appeals processes, pre-registration systems for recognized researchers, and transparent standards.

But this creates a potential economic barrier—only well-funded organizations might afford systematic evaluation. The individual grad student researcher remains vulnerable. It’s creating a two-tier system of safety research: the haves who can afford to participate in official programs, and the have-nots who remain legally exposed.

On July 22, 2024, Senators Schatz, Lujan, Welch, King, and Warner [sent OpenAI a letter](https://www.schatz.senate.gov/imo/media/doc/letter_to_openai.pdf) with pointed questions: Does OpenAI allow independent experts to test pre-release? Will you involve independent experts in governance? Will you make models available to US Government for pre-deployment testing?

OpenAI [responded July 31, 2024](https://www.washingtonpost.com/documents/cd2edf3d-c892-4293-b2d7-41c882d2e1fb.pdf), with vague promises about their “Safety & Security Committee”—still not external to the organization (and do they sign an NDA? Are they paid? Do they have real or perceived conflicts of interests?). The Senators’ inquiry frames the key federal questions: transparency and oversight. But notice what they didn’t ask: “What will you do when testing finds problems?” Even Congress is avoiding the hard question.

## III. U.S. State Approaches: California vs Texas

On [Monday](https://nitafarahany.substack.com/p/red-teaming-ai-inside-my-ai-law-and?r=1183hr), we wrestled with defining red-teaming. Today, let’s see how California and Texas actually answered those questions in law. Take a minute to skim [SB 53](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB53), and then we’ll do a deep statutory dive together. Then we’ll compare it with Texas’s approach to red-teaming for AI harms.

### California SB 53: The Mandate Approach

Let’s dissect SB 53’s requirements. It applies to [“frontier developers”](https://legiscan.com/CA/text/SB53/id/3270002/California-2025-SB53-Enrolled.html) (models trained with >10^26 operations)(if you don’t remember what a “FLOP” is, go [back to Class #7 and review](https://nitafarahany.substack.com/p/why-china-quit-us-chips-inside-my), then come back here), and “large frontier developers” (same plus >$500M annual revenue), covering both open and closed source models. They must test for “catastrophic risks” defined as mass casualties (>$500M damage or death/bodily harm), cyberattacks on critical infrastructure, weapon design assistance, and other comparable severe harms.

Notice what’s missing? The kinds of harms we are already seeing today. Like Individual harms, mental manipulation (check out [my post on how big of a deal this is today](https://staytuned.substack.com/p/cognitive-capture-chatbots-and-ai)), discrimination and bias in hiring or credit scoring, and interfering with democratic processes.

If you went back and looked at the definition of “catastrophic risk,” you should have answer (most likely) no to all three. The statute focuses on mass physical harm (remember when we talked about “[p-doom](https://www.fastcompany.com/90994526/pdoom-explained-how-to-calculate-your-score-on-ai-apocalypse-metric)”? It seems to be targeting some version of that).

And SB 53 is surprisingly vague about *how* testing must be conducted. Companies must report their testing procedures, risk assessment methods, mitigation measures, and third-party involvement (for large developers). But companies essentially grade their own homework.

When problems are found, normal risks must be reported within 15 days to the Office of Emergency Services. Imminent risk of death or injury? You’ve got 24 HOURS to do the reporting. There’s a public transparency report requirement before or concurrent with deployment, though companies can redact for trade secrets, cybersecurity, or public safety.

But here’s what’s shocking—and made your Duke Law counterparts visibly uncomfortable as they realized it—the law requires testing and disclosure **but NOT remediation**. You can find a catastrophic risk, report it, and deploy anyway.

But one more concern we shouldn’t overlook, is SB 53’s enforcement, which are civil penalties that max out at $1 million per violation with AG-only enforcement (no private right of action). OpenAI’s [valuation is roughly $500 billion](https://www.cnbc.com/2025/10/02/openai-share-sale-500-billion-valuation.html). One million dollars is 0.0002% of their value. That’s like fining someone making $100,000 about 20 cents. (One of your Duke Law counterparts tried to do the fast math for us on this. The math didn’t work out well on the fly, but they got the point, and hopefully you do now, too. It’s not much of a deterrent).

(On the bright side, the law [DOES provide whistleblower protections](https://time.com/7324105/ai-whistleblower-act-sb-53/) for reporting AI risks, so at least ethical technologists can act in accordance with their consciences).

\[Note: We’ll compare this to the EU AI Act’s approach to [conformity assessments](https://artificialintelligenceact.eu/article/43/) and the [UK AI Safety Institute’s government evaluation](https://www.gov.uk/government/publications/ai-safety-institute-approach-to-evaluations/ai-safety-institute-approach-to-evaluations) model in our international governance module later in the semester.\]

### [Texas HB 149:](https://legiscan.com/TX/text/HB149/id/3249139/Texas-2025-HB149-Enrolled.html) The Shield Approach

Texas took the opposite philosophy, focusing on specific harms like manipulation for self-harm, discrimination, social scoring, deepfakes, and privacy violations. The key innovation is Section 552.105(e): If you discover violations through “adversarial testing or red-team testing,” that discovery provides a defense against civil penalties. Texas recognizes that discovering violations through testing is responsible development, not something to penalize.

(On that note, does the Texas Law cover the [character.ai suicide cases](https://staytuned.substack.com/p/cognitive-capture-chatbots-and-ai)?)

They also created a [Regulatory Sandbox Program (Chapter 553)](https://statutes.capitol.texas.gov/Docs/BC/htm/BC.553.htm#553) where you can test AI with certain laws waived for up to 36 months. The attorney general can’t prosecute participants for violations during testing. It’s like Vegas for AI testing—what happens in the sandbox stays in the sandbox.

California says “you must test and tell us what you find (but you can still deploy).” Texas says “if you choose to test, we won’t punish you for what you find.” As a startup with limited resources, which would you choose?

## IV. Federal Approaches: Two Competing Visions

### [Trump’s AI Action Plan](https://www.whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf) (July 2025)

The plan focuses on red-teaming as national security, focusing on cyberattacks, CBRNE weapons (Chemical, Biological, Radiological, Nuclear, Explosives), and novel security vulnerabilities. CAISI at the Department of Commerce leads evaluation in partnership with agencies having CBRNE and cyber expertise. Testing happens in high-security data centers with results potentially classified. It focuses exclusively on national security risks, not ethics, bias, or social harms. If your AI discriminates in hiring, that’s not their problem. If it can design bioweapons, now we’re talking.

### The [Durbin-Hawley LEAD Act](https://www.judiciary.senate.gov/imo/media/doc/OLL25B47.pdf)

This bipartisan legislation takes a completely different approach using products liability. Developers are liable if they fail to exercise “reasonable care” in design, with “design” explicitly including “training, testing, auditing, and fine-tuning.” It covers physical injury, financial harm, and emotional distress.

Instead of mandating testing like California or calling for government testing infrastructure for national security risks like the Trump plan, they adapt traditional products liability law to AI. The Act makes developers liable for harm if they fail to exercise “reasonable care” in the design of AI systems, and the definition of “design” explicitly includes “training, testing, auditing, and fine-tuning.”

So if you don’t adequately test your AI system and it causes harm, you face liability. The Act covers everything from physical injury to financial harm to emotional distress, with both developers and deployers potentially liable. There’s also a foreign developer registration requirement, which means if you’re making AI available in the US from abroad, you must designate a US agent for service of process.

The genius is that they don’t prescribe specific testing methods; they just make you liable if you don’t test adequately and something goes wrong. Given our [discussion in Class XII](https://nitafarahany.substack.com/p/red-teaming-ai-inside-my-ai-law-and?r=1183hr) of how difficult it is to define *what red-teaming is*, or agree on *what to test in red-teaming*, the LEAD Act puts the burdens on the companies to figure it out. It basically says, do whatever testing you think is necessary because if something goes wrong, we’re coming for you.

## V. Concluding Thoughts

Today we’ve seen how AI red-teaming sits at a critical legal crossroads. Current law treats safety researchers as potential criminals, with CFAA, DMCA, and Terms of Service violations creating a chilling effect that deters the very testing we need for AI safety. In response, we’re witnessing a scramble for solutions across every level of governance. Longpre and colleagues propose voluntary safe harbors borrowed from cybersecurity, hoping companies will protect good-faith researchers.

California has taken the regulatory path, mandating testing and disclosure with million-dollar penalties for non-compliance. Texas flipped the script entirely, making red-teaming a shield against liability rather than an obligation. At the federal level, we see both the Durbin-Hawley LEAD Act’s products liability approach and the Trump Administration’s plan to essentially nationalize testing through defense and intelligence agencies.

Yet despite all these frameworks, none adequately answers the fundamental question: when red-teaming finds unfixable problems, then what? We can mandate testing, incentivize it, or nationalize it, but we still haven’t figured out what to do when we discover that an AI system’s most dangerous capabilities can’t be removed without destroying its usefulness. This is the governance challenge of our time – we’re requiring or encouraging the discovery of problems we don’t yet know how to solve.

## Your Homework:

1. **Share this post with ONE person** you think would benefit from learning more about AI red-teaming

1. **Read these two things today:** (1) My post on [Stay Tuned with Preet](https://open.substack.com/users/287059165-stay-tuned-with-preet?utm_source=mentions) about [AI ChatBots and the First Amendment](https://open.substack.com/pub/staytuned/p/cognitive-capture-chatbots-and-ai?r=1183hr&utm_campaign=post&utm_medium=web&showWelcomeOnShare=false), and (2) Vince Conitzer and colleagues [new paper about AI Testing Should Account for Sophisticated Strategic Behaviour](https://arxiv.org/abs/2508.14927v1).

**The entire class lecture is above, but for those of you who found today’s lecture valuable, and want to buy me a cup of coffee (THANK YOU!!), or who want to go deeper in the class, the class readings, video assignments, and virtual chat-based office-hours details are below.**

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [Monday’s Class XII](https://nitafarahany.substack.com/p/red-teaming-ai-inside-my-ai-law-and?r=1183hr)
2. [CFAA](https://www.justice.gov/jm/jm-9-48000-computer-fraud)
3. [Van Buren v. United States](https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf)
4. [A Safe Harbor for AI Evaluation and Red Teaming](https://arxiv.org/pdf/2403.04893)
5. [Digital Millennium Copyright Act (DMCA) § 1201](https://www.copyright.gov/legislation/dmca.pdf)
6. [Section 1201](https://www.law.cornell.edu/uscode/text/17/1201)
7. [Coordinated Vulnerability Disclosure](https://www.cisa.gov/resources-tools/programs/coordinated-vulnerability-disclosure-program)
8. [sent OpenAI a letter](https://www.schatz.senate.gov/imo/media/doc/letter_to_openai.pdf)
9. [responded July 31, 2024](https://www.washingtonpost.com/documents/cd2edf3d-c892-4293-b2d7-41c882d2e1fb.pdf)
10. [SB 53](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260SB53)
11. [“frontier developers”](https://legiscan.com/CA/text/SB53/id/3270002/California-2025-SB53-Enrolled.html)
12. [back to Class #7 and review](https://nitafarahany.substack.com/p/why-china-quit-us-chips-inside-my)
13. [my post on how big of a deal this is today](https://staytuned.substack.com/p/cognitive-capture-chatbots-and-ai)
14. [p-doom](https://www.fastcompany.com/90994526/pdoom-explained-how-to-calculate-your-score-on-ai-apocalypse-metric)
15. [valuation is roughly $500 billion](https://www.cnbc.com/2025/10/02/openai-share-sale-500-billion-valuation.html)
16. [DOES provide whistleblower protections](https://time.com/7324105/ai-whistleblower-act-sb-53/)
17. [Note: We’ll compare this to the EU AI Act’s approach to [conformity assessments](https://artificialintelligenceact.eu/article/43/)
18. [UK AI Safety Institute’s government evaluation](https://www.gov.uk/government/publications/ai-safety-institute-approach-to-evaluations/ai-safety-institute-approach-to-evaluations)
19. [Texas HB 149:](https://legiscan.com/TX/text/HB149/id/3249139/Texas-2025-HB149-Enrolled.html)
20. [Regulatory Sandbox Program (Chapter 553)](https://statutes.capitol.texas.gov/Docs/BC/htm/BC.553.htm#553)
21. [Trump’s AI Action Plan](https://www.whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf)
22. [Durbin-Hawley LEAD Act](https://www.judiciary.senate.gov/imo/media/doc/OLL25B47.pdf)
23. [Stay Tuned with Preet](https://open.substack.com/users/287059165-stay-tuned-with-preet?utm_source=mentions)
24. [AI ChatBots and the First Amendment](https://open.substack.com/pub/staytuned/p/cognitive-capture-chatbots-and-ai?r=1183hr&utm_campaign=post&utm_medium=web&showWelcomeOnShare=false)
25. [new paper about AI Testing Should Account for Sophisticated Strategic Behaviour](https://arxiv.org/abs/2508.14927v1)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://substackcdn.com/image/fetch/$s_!CqE9!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a572916-55cc-4b3c-aaf2-e48efdd0532b_4480x6720.jpeg](https://substackcdn.com/image/fetch/$s_!CqE9!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a572916-55cc-4b3c-aaf2-e48efdd0532b_4480x6720.jpeg). Description: Nita Farahany's avatar
2. [https://substackcdn.com/image/fetch/$s_!C80b!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F41545dc1-eab1-4399-8488-ab1480aba446_1024x608.png](https://substackcdn.com/image/fetch/$s_!C80b!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F41545dc1-eab1-4399-8488-ab1480aba446_1024x608.png)
3. [https://substackcdn.com/image/fetch/$s_!y1W0!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffadfffe3-c6a7-4343-a1be-f57497399aca_936x772.png](https://substackcdn.com/image/fetch/$s_!y1W0!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffadfffe3-c6a7-4343-a1be-f57497399aca_936x772.png)
4. [https://substackcdn.com/image/fetch/$s_!64eA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff2368fee-68dc-4c13-9fff-ddbecba5678b_936x584.png](https://substackcdn.com/image/fetch/$s_!64eA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff2368fee-68dc-4c13-9fff-ddbecba5678b_936x584.png)
5. [https://substackcdn.com/image/fetch/$s_!CqE9!,w_64,h_64,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a572916-55cc-4b3c-aaf2-e48efdd0532b_4480x6720.jpeg](https://substackcdn.com/image/fetch/$s_!CqE9!,w_64,h_64,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a572916-55cc-4b3c-aaf2-e48efdd0532b_4480x6720.jpeg). Description: User's avatar

## Change log

- **2026-12-17:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
