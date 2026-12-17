---
id: IS-EVD-2026-12-11-META-RESEARCHERS-DESCRIBE-A-MODEL-THAT-RECONSTRUCTS-THE-GIST-OF-FILM-CLIPS-SOUNDTRACKS-AND-DIALOGUE-A-PERSON-WATCHED-FROM-ABOUT-30
slug: 2026-12-11-meta-researchers-describe-a-model-that-reconstructs-the-gist-of-film-clips-soundtracks-and-dialogue-a-person-watched-from-about-30
title: "Evidence: Meta researchers describe a model that reconstructs the gist of film clips, soundtracks and dialogue a person watched from about 30 seconds of brain scans; the work is not yet peer reviewed"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2026-12-11-META-RESEARCHERS-DESCRIBE-A-MODEL-THAT-RECONSTRUCTS-THE-GIST-OF-FILM-CLIPS-SOUNDTRACKS-AND-DIALOGUE-A-PERSON-WATCHED-FROM-ABOUT-30
news_file: news/IS_NEWS_2026-12-11-meta-researchers-describe-a-model-that-reconstructs-the-gist-of-film-clips-soundtracks-and-dialogue-a-person-watched-from-about-30.md
publisher: "Tech Times"
url: https://www.techtimes.com/articles/332485/20261211/meta-unveils-brain-decoder-reportedly-adapts-new-viewer-5-scan-data-misses-exact-words.htm
archived_url: 
captured: 2026-12-17T07:13:42Z
capture_status: captured
http_status: 200
article_author: "Roger Satterfield"
published: 2026-12-11
public_domain: false
text_sha256: 28351cd621ee12d6e1e967d6aff21165e4f969584efd82177b30580cf0c6d8c8
current_sha256: 28351cd621ee12d6e1e967d6aff21165e4f969584efd82177b30580cf0c6d8c8
last_checked: 2026-12-17
raw_record: "Supabase news_snapshots, slug 2026-12-11-meta-researchers-describe-a-model-that-reconstructs-the-gist-of-film-clips-soundtracks-and-dialogue-a-person-watched-from-about-30, page SHA-256 5fcf942e29a36438c5760a784989925a56ffca69d709d644bda76e7b5d34b061"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Tech Times. Captured as evidence of the page on 2026-12-17; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: Meta researchers describe a model that reconstructs the gist of film clips, soundtracks and dialogue a person watched from about 30 seconds of brain scans; the work is not yet peer reviewed

**Captured 2026-12-17 as evidence of the page as it appeared that day. All rights belong to Tech Times.** This archive did not write it and takes no credit for it. Read the original at [https://www.techtimes.com/articles/332485/20261211/meta-unveils-brain-decoder-reportedly-adapts-new-viewer-5-scan-data-misses-exact-words.htm](https://www.techtimes.com/articles/332485/20261211/meta-unveils-brain-decoder-reportedly-adapts-new-viewer-5-scan-data-misses-exact-words.htm).

- **Original:** [https://www.techtimes.com/articles/332485/20261211/meta-unveils-brain-decoder-reportedly-adapts-new-viewer-5-scan-data-misses-exact-words.htm](https://www.techtimes.com/articles/332485/20261211/meta-unveils-brain-decoder-reportedly-adapts-new-viewer-5-scan-data-misses-exact-words.htm)
- **Written by:** Roger Satterfield
- **Published (as stated by the source):** 2026-12-11
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2026-12-11-meta-researchers-describe-a-model-that-reconstructs-the-gist-of-film-clips-soundtracks-and-dialogue-a-person-watched-from-about-30.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Tech Times.
- **Fingerprint (SHA-256 of the captured text):** `28351cd621ee12d6e1e967d6aff21165e4f969584efd82177b30580cf0c6d8c8`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `5fcf942e29a36438c5760a784989925a56ffca69d709d644bda76e7b5d34b061`).

## Captured text

Meta's Brain & AI team [announced a brain decoder](https://github.com/facebookresearch/brain-perception-decoder) on December 10 that turns up to 30 seconds of fMRI brain scans into a matching video clip, soundtrack and dialogue transcript. The Chinese-language outlet Eastmoney [reports the model reached](https://finance.eastmoney.com/a/202612113952794913.html) 77% to 90% of a dedicated model's score on a new person after fine-tuning on just 5% of that person's data. That figure bears on the main privacy defense the authors offer: that misuse is blocked by [hours of scanning, consent and cooperation](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/) that decoding demands.

The model [recovers scene gist](https://github.com/facebookresearch/brain-perception-decoder), not exact pixels, waveforms or words, according to its GitHub repository. [Character identities are not preserved](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/) and dialogue rarely matches word for word, according to OfficeChai's reading of the authors' stated limits. The brain-reading component builds on Meta's [Universal Brain Model](https://alphasignal.ai/model/meta-s-universal-brain-reads-five-brain-signal-types-with-one-open-model), which Meta released the same week.

The question for readers is not whether a machine reads minds. It is how much of the protection against that rests on per-person scan time, and the reported numbers suggest that part is shrinking while the output stays blurry.

### Fine-Tuning on 5% of Scan Data Reportedly Lifts New-Viewer Scores to 77% to 90%

Eastmoney reports that a model applied to new participants [scored 41% to 55%](https://finance.eastmoney.com/a/202612113952794913.html) of a subject-specific model's score on a metric it calls "super-random decoding," and that fine-tuning on 5% of the new participant's data raised that to 77% to 90%. The coverage does not define the metric or say what the 5% is measured against. If a new person had a recording budget like the 65.6 hours per participant reported for the training data, 5% would equal about 3.3 hours, by simple arithmetic.

Earlier fMRI decoders were tied to the person they were trained on. In a 2023 Nature Neuroscience study, University of Texas at Austin researchers found that a language decoder trained on one person [could not decode another person's](https://www.nih.gov/news-events/nih-research-matters/brain-decoder-turns-persons-brain-activity-into-words) brain data. The new repository says information is carried by both [participant-specific patterns and large-scale patterns](https://github.com/facebookresearch/brain-perception-decoder) that are partly shared across participants. In that reading, a model trained on other people can reuse only the shared part, which makes the fine-tuning share the number to watch.

One thing the figures do not show is whether a viewer can defeat the decoder. In the Texas study, when participants focused on other tasks such as naming animals, the decoder [could not reproduce the story](https://www.nih.gov/news-events/nih-research-matters/brain-decoder-turns-persons-brain-activity-into-words). Coverage of the new manuscript reviewed for this story reports no resistance test, so the cooperation half of the barrier remains untested in public material. Jerry Tang, who led the Texas work, [told Physics World](https://physicsworld.com/a/decoder-generates-language-from-non-invasive-brain-scans/) that "nobody's brain should be decoded without their co-operation."

### Two-Stage Design Predicts Model Embeddings From fMRI, Then Generators Invent Detail

OfficeChai [describes a two-stage design](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/). For each fMRI frame, one every 1.49 seconds, the decoder predicts the internal representations that pretrained AI models would produce for that moment of the film. The report names V-JEPA 2.1 and CLIP for video, CLAP for sound and Meta's Muse Glimmer 30B for language. The model takes [up to 30 seconds](https://github.com/facebookresearch/brain-perception-decoder) of fMRI, about 20 frames at that spacing, and existing generators render the output. Those generators are LTX-Video and LTX-2.5 for video, AudioLDM for sound and Muse Glimmer for dialogue, according to [OfficeChai's generator list](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/).

Predicting embeddings targets meaning rather than pixels, and a generator conditioned on that meaning fills in everything else. That is how a hallucinated chair appears in a reconstructed scene, one example of invented detail OfficeChai reports.

The brain signal is also slow. fMRI tracks blood-flow changes rather than neurons firing, and the response [begins about 2 seconds](https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging) after neural activity, peaks at about 4 to 6 seconds and lasts more than 10 seconds. Each frame therefore reflects several seconds of film. That blur is consistent with [an example Eastmoney gives](https://finance.eastmoney.com/a/202612113952794913.html) from *Friends*: a line rendered as "that's no good thing" came back, in Eastmoney's translation, as "that can't be right," similar in mood but different in content.

The Universal Brain Model feeds EEG, MEG, intracranial EEG, fMRI and fNIRS recordings through [modality-specific input layers](https://alphasignal.ai/model/meta-s-universal-brain-reads-five-brain-signal-types-with-one-open-model) into one shared encoder. It was pretrained on 113,000 hours of public recordings from 526 studies and more than 35,000 people. Its weights carry a [non-commercial CC BY-NC 4.0 license](https://huggingface.co/facebook/universal-brain-tiny). The decoder is [built on that model](https://agihunt.info/en/e/1a25f792468685fbb51d34298e6) and fine-tuned for video, sound and language.

### Scans of Four Viewers Over 262.5 Hours Back Reported Wins on 16 of 17 Metrics

The team used the [Courtois NeuroMod dataset](https://pennlinc.github.io/AI2D/docs/datasets/cneuromod), a project funded by the Courtois foundation and [affiliated with Université de Montréal](https://courtois-neuromod-docs.readthedocs.io/en/latest/ACCESS.html), in which four participants who shared their data without restriction watched films and TV in an MRI scanner. The material included [six seasons of Friends](https://zenodo.org/records/8164368), [The Bourne Supremacy](https://courtois-neuromod-docs.readthedocs.io/en/2020-alpha/DATASETS.html), The Wolf of Wall Street, Hidden Figures and parts of the BBC's Life. Eastmoney [puts the total at 262.5 hours](https://finance.eastmoney.com/a/202612113952794913.html) of fMRI, about 65.6 hours per person.

Reports differ on per-person hours. Jean-Rémi King's thread, as summarized by [AGI Hunt, says 63 hours each](https://agihunt.info/en/e/1a25f792468685fbb51d34298e6), while Eastmoney gives an average of about 65.6 hours. The public pages do not say why the figures differ.

[OfficeChai reports these scores](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/) for the new decoder against the best rival on each modality. The page describes the metric only as the main cross-modal measure and does not name the rival decoders.

| Modality | Brain Perception Decoder | Best prior decoder | 
|---|---|---|
| Video | 0.889 | 0.645 | 
| Sound | 0.935 | 0.852 | 
| Language | 0.883 | 0.696 | 

On held-out viewing sessions the model reportedly beat every baseline on 16 of 17 metrics. On entire films it had never seen, scores fell for every method, but the model still led on all 17. Multimodal language-model judges confirmed 94 of 96 video concepts (about 98%) and 77 of 81 audio concepts (about 95%) on held-out data.

The repository adds that the model [can surface decodable features](https://github.com/facebookresearch/brain-perception-decoder) without being told what to look for, such as how many people are on screen, the gender of voices and dialogue topics, and that visual, auditory and language information is best decoded from the expected brain areas.

### Can Meta's Brain Decoder Read Private Thoughts?

Meta's framing, as reported by Eastmoney, is that the decoder recovers [external information received while watching](https://finance.eastmoney.com/a/202612113952794913.html) a film, not private thoughts, intentions or memories. The authors argue the real barrier to misuse is physical: it takes [hours in a multi-ton scanner](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/), with consent and active cooperation. That describes present conditions, not a guarantee, and the manuscript's own discussion is not public.

Earlier fMRI work has gone beyond perception. The Texas decoder could [identify which of five brief stories](https://www.nih.gov/news-events/nih-research-matters/brain-decoder-turns-persons-brain-activity-into-words) participants imagined telling. fMRI also needs a large scanner and long acquisition times, so Brain Perception Decoder is [not a real-time brain-computer interface](https://finance.eastmoney.com/a/202612113952794913.html).

### Four States Protect Neural Data, but Federal MIND Act Remains in Committee

[California, Colorado, Connecticut and Montana](https://fpf.org/blog/the-neural-data-goldilocks-problem-defining-neural-data-in-u-s-state-privacy-laws/) have enacted laws regulating neural data. Connecticut's [took effect July 1, 2026](https://www.techtimes.com/articles/319408/20260630/connecticut-classifies-brain-data-sensitive-starting-july-1-new-rights-eeg-wearable-users.htm). According to The Transmitter, as relayed by Tech Times, none of the four [directly reaches academic labs](https://www.techtimes.com/articles/332237/20261204/brain-implant-decoding-ruxytrace-finds-unmodified-qwen-guesses-unless-it-writes-sentence-first.htm), because they target companies handling consumer data.

At the federal level, Sens. Chuck Schumer, Maria Cantwell and Ed Markey introduced the Management of Individuals' Neural Data Act (S. 2925) on September 29, 2025, and it was [referred to the Senate Commerce Committee](https://www.govinfo.gov/app/details/BILLS-119s2925is). The bill would direct the Federal Trade Commission (FTC) to study neural-data governance and the Office of Science and Technology Policy to [issue guidance on federal agencies' use](https://www.csis.org/analysis/when-thought-becomes-data-mind-act-and-coming-debate-over-neurotechnology) of the data. Analysts differ on its reach: CSIS says it would empower the FTC to develop a regulatory framework, while [Davis Wright Tremaine says](https://www.dwt.com/blogs/privacy--security-law-blog/2025/10/senate-mind-act-neural-data-ftc-regulation) it would not create a new federal regulatory scheme. The United States has [no comprehensive federal privacy law](https://www.csis.org/analysis/when-thought-becomes-data-mind-act-and-coming-debate-over-neurotechnology), and HIPAA generally does not apply to neural data. Nothing in the coverage says how any of these rules apply to a research model trained on scans of consenting volunteers.

### Meta Names Conscious but Unresponsive Patients as Possible Use; NEJM Found Covert Awareness in 25%

Meta says the work may someday help [identify conscious patients who cannot respond](https://finance.eastmoney.com/a/202612113952794913.html) through outward behavior. A 2024 *New England Journal of Medicine* study [detected cognitive motor dissociation](https://pmc.ncbi.nlm.nih.gov/articles/PMC7617195/) in 60 of 241 participants (25%) who showed no observable response to commands, using task-based fMRI or EEG. The authors write that failing to identify the condition could affect life-sustaining treatment decisions.

That study asked patients to perform mental tasks, such as motor imagery commands, and looked for matching brain patterns. Brain Perception Decoder reconstructs what a person is watching and hearing, and no public material shows it has been tested on patients.

### Unpublished Manuscript, Unreleased Code and Four Participants Limit Verification

- **No peer review.** The repository cites Careil et al., 2026, as [an unpublished manuscript](https://github.com/facebookresearch/brain-perception-decoder).
- **No code yet.** The repository says code will be released upon acceptance and lists an MIT license.
- **One outlet's scores.** The reported scores and generator list come from [OfficeChai's reading of the materials](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/), and the prior decoders and metrics behind "best rival" are not named in the coverage.
- **Small, skewed sample.** Four participants is too few, and the authors say larger studies are needed. OfficeChai also reports training data dominated by a 1990s sitcom, which introduces bias.

### Meta's Brain & AI Team Moved From MEG Images to Typing to Movie Scenes

King's team has spent years on this problem. An October 2023 study [reconstructed images a person was viewing](https://ai.meta.com/blog/brain-ai-image-decoding-meg-magnetoencephalography) from MEG recordings. In February 2025 Meta showed sentences decoded from non-invasive recordings of people typing, [accurately decoding up to 80%](https://ai.meta.com/blog/brain-ai-research-human-communication) of characters. A University of Texas semantic decoder had earlier [turned fMRI into continuous text](https://www.actuia.com/actualite/des-chercheurs-decodent-le-langage-grace-a-lirm-fonctionnelle-et-gpt-1/). A 2023 National University of Singapore and Chinese University of Hong Kong team had already [reconstructed video from fMRI](https://www.vice.com/en/article/ai-reconstructs-high-quality-video-directly-from-brain-readings-in-study) with Stable Diffusion in its MinD-Video model.

The new work reconstructs video, sound and language together from [up to 30 seconds](https://github.com/facebookresearch/brain-perception-decoder) of fMRI. Meta's Alexandr Wang [announced it on X](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/).

For readers weighing the claim, the pieces fit together this way. The output is scene gist, not words, because generators fill in what slow blood-flow signals cannot supply. The reported calibration cost for a new person is small, [5% of a person's data](https://finance.eastmoney.com/a/202612113952794913.html) to reach 77% to 90% of a dedicated model's score, but it comes from one outlet's report on an unpublished manuscript. The remaining safeguards are the scanner itself and the viewer's cooperation, and public material does not yet show whether cooperation can be defeated. The manuscript, the code release and any resistance test are where to check.

## Frequently Asked Questions

### Can AI read your mind from a brain scan?

Not in the everyday sense. Brain Perception Decoder reconstructs the gist of what a person watched and heard while inside a scanner, and Meta says it recovers external information, not private thoughts, intentions or memories. fMRI [measures blood-flow changes](https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging), not neurons firing.

### How much scan time does Meta's decoder need for a new person?

Eastmoney reports that fine-tuning on [5% of a new participant's data](https://finance.eastmoney.com/a/202612113952794913.html) lifted the model to 77% to 90% of a dedicated model's score, up from 41% to 55% with no fine-tuning. The coverage does not say what the 5% is measured against, and the manuscript is unpublished.

### Why does the reconstructed video get the scene right but the characters wrong?

The decoder predicts the internal representations of pretrained AI models, and separate generators turn those into video, sound and dialogue. The reconstructions often capture scene gist but [do not preserve character identities](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/), and the generators add invented details.

### Does any law stop someone from decoding brain scans without consent?

California, Colorado, Connecticut and Montana have neural-data laws [aimed at companies handling consumer data](https://www.techtimes.com/articles/332237/20261204/brain-implant-decoding-ruxytrace-finds-unmodified-qwen-guesses-unless-it-writes-sentence-first.htm), and the federal MIND Act, still in committee, would [direct an FTC study](https://www.govinfo.gov/app/details/BILLS-119s2925is). In practice, a decoder like this needs hours in a scanner and, in the [2023 Texas study](https://www.nih.gov/news-events/nih-research-matters/brain-decoder-turns-persons-brain-activity-into-words), a cooperating participant. Whether the new model needs that cooperation has not been reported.

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [announced a brain decoder](https://github.com/facebookresearch/brain-perception-decoder)
2. [reports the model reached](https://finance.eastmoney.com/a/202612113952794913.html)
3. [hours of scanning, consent and cooperation](https://officechai.com/ai/metas-brain-perception-decoder-reconstructs-movies-people-watched-from-their-fmri-scans-video-sound-and-dialogue-together/)
4. [Universal Brain Model](https://alphasignal.ai/model/meta-s-universal-brain-reads-five-brain-signal-types-with-one-open-model)
5. [could not decode another person's](https://www.nih.gov/news-events/nih-research-matters/brain-decoder-turns-persons-brain-activity-into-words)
6. [told Physics World](https://physicsworld.com/a/decoder-generates-language-from-non-invasive-brain-scans/)
7. [begins about 2 seconds](https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging)
8. [non-commercial CC BY-NC 4.0 license](https://huggingface.co/facebook/universal-brain-tiny)
9. [built on that model](https://agihunt.info/en/e/1a25f792468685fbb51d34298e6)
10. [Courtois NeuroMod dataset](https://pennlinc.github.io/AI2D/docs/datasets/cneuromod)
11. [affiliated with Université de Montréal](https://courtois-neuromod-docs.readthedocs.io/en/latest/ACCESS.html)
12. [six seasons of Friends](https://zenodo.org/records/8164368)
13. [The Bourne Supremacy](https://courtois-neuromod-docs.readthedocs.io/en/2020-alpha/DATASETS.html)
14. [California, Colorado, Connecticut and Montana](https://fpf.org/blog/the-neural-data-goldilocks-problem-defining-neural-data-in-u-s-state-privacy-laws/)
15. [took effect July 1, 2026](https://www.techtimes.com/articles/319408/20260630/connecticut-classifies-brain-data-sensitive-starting-july-1-new-rights-eeg-wearable-users.htm)
16. [directly reaches academic labs](https://www.techtimes.com/articles/332237/20261204/brain-implant-decoding-ruxytrace-finds-unmodified-qwen-guesses-unless-it-writes-sentence-first.htm)
17. [referred to the Senate Commerce Committee](https://www.govinfo.gov/app/details/BILLS-119s2925is)
18. [issue guidance on federal agencies' use](https://www.csis.org/analysis/when-thought-becomes-data-mind-act-and-coming-debate-over-neurotechnology)
19. [Davis Wright Tremaine says](https://www.dwt.com/blogs/privacy--security-law-blog/2025/10/senate-mind-act-neural-data-ftc-regulation)
20. [detected cognitive motor dissociation](https://pmc.ncbi.nlm.nih.gov/articles/PMC7617195/)
21. [reconstructed images a person was viewing](https://ai.meta.com/blog/brain-ai-image-decoding-meg-magnetoencephalography)
22. [accurately decoding up to 80%](https://ai.meta.com/blog/brain-ai-research-human-communication)
23. [turned fMRI into continuous text](https://www.actuia.com/actualite/des-chercheurs-decodent-le-langage-grace-a-lirm-fonctionnelle-et-gpt-1/)
24. [reconstructed video from fMRI](https://www.vice.com/en/article/ai-reconstructs-high-quality-video-directly-from-brain-readings-in-study)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://d.techtimes.com/en/full/468907/meta.jpg?w=836&f=f3966b6577a5e0de32d8a17751d45a32](https://d.techtimes.com/en/full/468907/meta.jpg?w=836&f=f3966b6577a5e0de32d8a17751d45a32). Description: Meta. Caption: Mariia Shalabaieva/Unsplash

## Change log

- **2026-12-17:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
