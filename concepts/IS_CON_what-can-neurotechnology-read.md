---
id: IS-CON-WHAT-CAN-NEUROTECHNOLOGY-READ
title: Concept — What can neurotechnology read today: your sight, your imagery, your words?
collection: concepts
doc_type: concept
basis: documented
origin: ai
theme: neurotech
audience: [household, policy, press]
topics: [technology, surveillance, law-government]
verification: unverified
series: [home-body-mind]
generated_by: scripts/export_concepts_md.mjs
word_count: 1415
author: Sean C. Harris
copyright: © 2026 Sean C. Harris. All Rights Reserved.
disclaimer: meta/IS_META_terms.md
---
# What can neurotechnology read today: your sight, your imagery, your words?

*Independent research compiled from public records for informational purposes only. Not legal, medical, or investment advice. Every concept states its BASIS, its ORIGIN, its THEME and the readers it was written for. The basis tiers are ranked, and never blended inside a single concept: a reader who accepts only `documented` entries can still rely on every one of those and discard the rest without unpicking anything. `testimony` is a dated first-person report, verified by nobody, and says so on its own face wherever it appears. Causes are reported as attributed, never asserted. See `meta/IS_META_terms.md`.*

**Basis: documented.** A source, ruling or official record supports this directly.  
**Origin: ai.** Derived by AI analysis of the dataset.  
**Theme: Neurotechnology.**  
**Written for: Households and individuals · Legislators and regulators · Press and researchers.**

**Not independently verified.**

**Series: Home, body, mind: research concepts, part 2 of 4.** 1. [Are you experiencing any of these symptoms?](IS_CON_are-you-experiencing-these-symptoms.md) · 2. What can neurotechnology read today: your sight, your imagery, your words? (this concept) · 3. [Unintended transparency: can anyone see inside your home, or your body?](IS_CON_unintended-transparency.md) · 4. [Sexual harassment in the machine](IS_CON_sexual-harassment-in-the-machine.md)

*A research concept: an assumption, tested against published research, with the rights it touches.*

### Working assumption

*Assumption: technology can read what a person sees, what they imagine, and the words they intend.*

### What it would require

Brain activity produces tiny electrical voltages, magnetic fields far weaker than Earth's, and changes in blood flow. All of them have to be measured **at the head**.

| Method | Measures | Equipment | Distance |
|---|---|---|---|
| EEG | Voltage on the scalp | Electrode cap | Touching |
| MEG | Magnetic field | Sensor helmet, in a magnetically shielded room | Millimetres to centimetres |
| fMRI | Blood oxygen | MRI scanner | Inside the magnet |
| Implanted electrodes | Neuron activity directly | Surgery | On or in the brain |

The signals fade steeply with distance. Wireless headsets use radio only to send the data after it has been recorded at the scalp. Decoding also needs **hours of that person's own recordings**, paired with what they were seeing, reading or typing, to train an AI model.

### What the research shows

- **Sight.** MindEye2 (2024) reconstructs approximate images of what people viewed from fMRI scans, with about an hour of a new person's data. A 2026 study reported by MIT Technology Review did similar reconstruction. MindDiffuser (2026) applied the methods to EEG and MEG.
- **Imagery.** MIRAGE (2026) reconstructed images that people *imagined*, from scanner data.
- **Words.** Meta's Brain2Qwerty v2 (June 2026) decoded typed sentences from MEG: 61% of words correct on average, and 78% at best, with nine volunteers recorded for about ten hours each. In China (November 2026), an all-day scalp electrode reached over 94% accuracy in visual mind-typing (choosing characters by looking at them) and recorded steadily through eight hours of daily activity. The University of Technology Sydney's DeWave (2023) turned EEG-cap signals into text during silent reading, with modest accuracy. The University of Texas (2023) recovered the gist of continuous language from fMRI, only with the person's cooperation.
- **Implanted systems.** In China, two systems decode Mandarin speech using electrodes implanted in people with epilepsy: INSIDE with Huashan Hospital (2025), and NeuroXess (2025).
- **A reality check.** A 2026 study from Chinese universities (ACL 2026) found that, on the field's main benchmark, earlier EEG-to-text models scored about as well on random noise as on real brain data. The fluent text came from the language model, not the brain. On better data, EEG carried weak but real language information.
- **Where it is heading.** Wearable MEG helmets (Cerca Magnetics, with sensors from QuSpin), all-day scalp electrodes (China), and ultrasound through the skull (Bridge Neurotech).
- **Putting images in** is a separate problem. Visual prostheses, such as Neuralink's Blindsight, need a brain implant.

### Where this leaves the assumption

**Supported only under conditions.**

- Approximate reconstructions of sight, imagined images and intended words are real and improving ([neural decoding](/glossary/neural-decoding)).
- Every published method needs sensors on or around the head (or an implant), hours of the person's own recordings, and their cooperation.
- No published method reads a brain at a distance, or covertly.
- The output is an AI approximation, not a camera feed or a transcript.

### In closing

Mental privacy is moving from a laboratory question to an everyday one as the sensors become wearable. The protection is the same as the requirement: brain data starts at a sensor you can see, and a growing number of places treat it as sensitive in law ([neural privacy](/glossary/neural-privacy)). Know what you are wearing, what it records, and who receives the data.

**What you can do**

- Read the data terms of any headband, earbud or wellness device that measures brain activity.
- Ask what is stored, and where.
- Learn your rights: see [Neurorights and the law](/neurorights).

### Rights this touches

| | Reach | In plain words |
|---|---|---|
| **Your mind** | Directly | Decoding sight, imagery or words reads the most private thing a person has. |
| **Your body** | Partly | Every published decoder needs sensors on or in the head, so consent to the device is the first protection. |
| **Your home** | Not touched | No published method reads a brain through walls or from a distance. |

- **Your mind.** United States: freedom of thought is the foundation of the First Amendment (*Stanley v. Georgia*, 1969; settled as a principle). Whether decoded brain data can be compelled under the Fifth Amendment is undecided (open). Colorado and California protect neural data as sensitive personal information (2024; settled; see the [Colorado Privacy Act](/glossary/colorado-privacy-act)). International: the right to hold thoughts without interference is absolute (ICCPR Article 18; settled). Chile's constitution protects brain activity (2021), and its Supreme Court ordered neural data deleted (2023; settled in Chile). UNESCO's 2025 recommendation (guidance).
- **Your body.** Informed consent to any device placed on or in the body (settled).

*This is general information about rights, not legal advice. Laws differ by country and state and change over time. See [Neurorights and the law](/neurorights).*

**To share:** *Research concept: AI can approximate what a person sees, imagines or types, but only with sensors on the head, hours of their own data and their cooperation. No remote method is published.*

## What this does not answer

- Whether decoded brain data counts as testimony under the US Fifth Amendment has not been decided.

## References

- [MindEye2 (2024)](https://arxiv.org/abs/2403.11207)
- [MindEye (2023)](https://arxiv.org/abs/2305.18274)
- [MIT Technology Review, AI reconstructs what you're looking at (1 October 2026)](https://www.technologyreview.com/2026/10/01/1145588/ai-mind-reading-reconstructs-what-youre-looking-at/)
- [MIRAGE (2026)](https://arxiv.org/abs/2605.17198)
- [MindDiffuser (2026)](https://arxiv.org/abs/2606.00121)
- [Meta AI, Brain2Qwerty v2 (June 2026)](https://ai.meta.com/blog/brain2qwerty-brain-ai-human-communication/)
- [The Star (from SCMP), China's all-day non-invasive electrode (10 November 2026)](https://www.thestar.com.my/tech/tech-news/2026/11/10/chinas-comfortable-brain-reading-device-achieves-94-mind-typing-accuracy-in-day-long-use)
- [University of Technology Sydney, DeWave (2023)](https://www.uts.edu.au/news/tech-design/portable-non-invasive-mind-reading-ai-turns-thoughts-text)
- [Nature Neuroscience, semantic language decoding from fMRI (2023)](https://www.nature.com/articles/s41593-023-01304-9)
- [ACL 2026, Is EEG-to-Text Feasible in Real-World Scenarios?](https://aclanthology.org/2026.acl-long.61.pdf)
- [Chinese EEG sentence decoding (arXiv 2506.00854)](https://arxiv.org/abs/2506.00854)
- [Xinhua, implanted Mandarin speech decoding, Shanghai (July 2025)](https://en.people.cn/n3/2025/0718/c90000-20342258.html)
- [Xinhua, implanted Mandarin speech decoding, NeuroXess (January 2025)](https://en.people.cn/n3/2025/0103/c90000-20261633.html)
- [University of Nottingham, Cerca Magnetics wearable MEG](https://www.nottingham.ac.uk/physics/news/school-spin-out-company-signals-quantum-leap-for-brain-imaging.aspx)
- [Physics World, wearable MEG](https://physicsworld.com/a/wearable-scanner-measures-brain-function-in-people-on-the-move/)
- [Blindsight readiness questions (November 2026)](https://drug-dev.com/?p=150615)
- [Stanley v. Georgia (1969)](https://www.law.cornell.edu/supremecourt/text/394/557)
- [Colorado HB24-1058, neural data](https://leg.colorado.gov/bills/hb24-1058)
- [California SB 1223, neural data](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202320240SB1223)
- [Chile, Law 21.383 (2021 constitutional amendment)](https://www.bcn.cl/leychile/navegar?idNorma=1166983)
- [International Covenant on Civil and Political Rights](https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-civil-and-political-rights)
- [UNESCO, recommendation on the ethics of neurotechnology (November 2025)](https://unesco.org.uk/news/unesco-adopts-first-global-framework-on-neurotechnology-ethics)

*Sources are cited for what each one reports. Research results show what a system did in a laboratory, with the equipment and consent described; they do not show that any system is being used on any person. Court rulings are cited for what the court decided; "open" marks a question no court has settled.*

## Scope

This research concept reports published research and law. It does not establish that any person's brain activity has been read without their knowledge.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
