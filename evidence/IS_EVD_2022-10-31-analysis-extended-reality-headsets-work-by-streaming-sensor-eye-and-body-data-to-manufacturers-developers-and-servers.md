---
id: IS-EVD-2022-10-31-ANALYSIS-EXTENDED-REALITY-HEADSETS-WORK-BY-STREAMING-SENSOR-EYE-AND-BODY-DATA-TO-MANUFACTURERS-DEVELOPERS-AND-SERVERS
slug: 2022-10-31-analysis-extended-reality-headsets-work-by-streaming-sensor-eye-and-body-data-to-manufacturers-developers-and-servers
title: "Evidence: Extended reality headsets work by streaming sensor, eye and body data to manufacturers, developers and servers"
collection: evidence
doc_type: evidence-capture
news_id: IS-NEWS-2022-10-31-ANALYSIS-EXTENDED-REALITY-HEADSETS-WORK-BY-STREAMING-SENSOR-EYE-AND-BODY-DATA-TO-MANUFACTURERS-DEVELOPERS-AND-SERVERS
news_file: news/IS_NEWS_2022-10-31-analysis-extended-reality-headsets-work-by-streaming-sensor-eye-and-body-data-to-manufacturers-developers-and-servers.md
publisher: "Future of Privacy Forum"
url: https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/
archived_url: 
captured: 2026-12-17T07:35:21Z
capture_status: captured
http_status: 200
article_author: "What Gets Measured Gets Governed Benchmarking Privacy; Deployment READ MORE"
published: 2022-10-31
public_domain: false
text_sha256: 1c0dc62d9820b414f7ee733b5d389258ec327da380bcf77a60300d91152e1fba
current_sha256: 1c0dc62d9820b414f7ee733b5d389258ec327da380bcf77a60300d91152e1fba
last_checked: 2026-12-17
raw_record: "Supabase news_snapshots, slug 2022-10-31-analysis-extended-reality-headsets-work-by-streaming-sensor-eye-and-body-data-to-manufacturers-developers-and-servers, page SHA-256 35ad03d2a6902eeddbbcc0d891e7c3e3ea3afe122b041222eeae074ae2a7b990"
collected_by: "Sean C. Harris, invisibleships.com"
copyright: "The article belongs to Future of Privacy Forum. Captured as evidence of the page on 2026-12-17; not republished on invisibleships.com."
disclaimer: meta/IS_META_terms.md
---
# Evidence: Extended reality headsets work by streaming sensor, eye and body data to manufacturers, developers and servers

**Captured 2026-12-17 as evidence of the page as it appeared that day. All rights belong to Future of Privacy Forum.** This archive did not write it and takes no credit for it. Read the original at [https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/).

- **Original:** [https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/)
- **Written by:** What Gets Measured Gets Governed Benchmarking Privacy; Deployment READ MORE
- **Published (as stated by the source):** 2022-10-31
- **Internet Archive copy:** none yet
- **This archive's summary:** `news/IS_NEWS_2022-10-31-analysis-extended-reality-headsets-work-by-streaming-sensor-eye-and-body-data-to-manufacturers-developers-and-servers.md`
- **Collected by:** Sean C. Harris, invisibleships.com. Written by and belongs to Future of Privacy Forum.
- **Fingerprint (SHA-256 of the captured text):** `1c0dc62d9820b414f7ee733b5d389258ec327da380bcf77a60300d91152e1fba`
- **Full page as fetched:** kept as the raw record in this archive's database (`news_snapshots`, SHA-256 `35ad03d2a6902eeddbbcc0d891e7c3e3ea3afe122b041222eeae074ae2a7b990`).

## Captured text

# Understanding Extended Reality Technology & Data Flows: XR Functions

**This post is the first in a two-part series on extended reality (XR) technology, providing an overview of the technology and associated privacy and data protection risks.**

**Click [here](https://fpf.org/wp-content/uploads/2022/10/XR-Infographic-Screen-reader-friendly-version.pdf) for FPF’s infographic, “Understanding Extended Reality Technology & Data Flows.”** 

### **I. Introduction**

Today’s virtual (VR), mixed (MR), and augmented (AR) reality environments, collectively known as extended reality (XR), are powered by the interplay of multiple sensors, [large volumes and varieties of data](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4202913), and various algorithms and automated systems, such as machine learning (ML). These complex relationships enable functions like gesture-based controls and eye tracking, without which XR experiences would be [less immersive](https://standards.ieee.org/wp-content/uploads/import/governance/iccom/extended-reality-anonymity-privacy.pdf) or unable to function at all. However, these experiences often depend on sensitive personal information, and the collection, processing, and transfer of this data to other parties may pose [privacy and data protection risks](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4202913) to both users and bystanders.

This blog post analyzes the XR data flows that are featured in FPF’s infographic, “Understanding Extended Reality Technology & Data Flows.” This post focuses on some of the functions that XR devices support today and may support in the near future, analyzing the kinds of sensors, data types, data processing, and transfers to other parties that enable these functions. The next blog post will identify some of the privacy and data protection issues that XR technologies raise.

### **II. XR Functions**

XR devices use several sensors to gather personal data about users and their surroundings. Devices may also log other types of data: data about a person’s location when the device connects to GPS, cell towers, or other connected devices around it; data about the device’s hardware and software; and usage and telemetry data. Devices utilize this data and may further transfer it to enable a variety of functions, which are the technologies that power use cases. For example, eye tracking is a function that enables the use case of optimized graphics.

**A. Mapping and Understanding the User’s Environment**

Sensors on XR devices may work in tandem to collect various kinds of data—such as surrounding audio, the device’s acceleration, orientation, and environment depth data—to [map](https://ai.facebook.com/blog/powered-by-ai-oculus-insight/) and [find objects](https://venturebeat.com/games/meta-quest-pro-vr-headset-for-the-enterprise-debuts-october-25-at-1500/) in the user’s physical environment. Mapping the space entails constructing three-dimensional representations of the user’s environment in order to accurately situate users and content within a virtual space. Understanding the user’s environment involves identifying physical objects or surfaces in the user’s space to help place virtual content. These functions may enable shared experiences and other use cases.

To map and identify objects in the user’s environment, XR devices collect data across a number of sensors, such as [microphones](https://resources.magicleap.com/en-us/privacy/privacy-policy), cameras, depth sensors, and [inertial measurement units](https://www.theverge.com/2022/5/5/23058193/microsoft-hololens-moving-platform-cars-boats-vehicles-volkswagen-driving-hud) (IMUs), which measure movement and orientation. When a sensor is experiencing a performance problem or certain sensor data is not available, the device may utilize other sensors, which may implicate a less accurate [data proxy or fallback](https://www.andreasjakl.com/basics-of-ar-slam-simultaneous-localization-and-mapping/). For example, if photons from a depth sensor fail to indicate a user’s position, the device [may use an AI system](https://www.youtube.com/watch?v=S0fEh4UdtT8) to fill in the sensory gap using pixels closest to the area where the depth sensor directed the photons.

Once the device has gathered data through its sensors, the device and XR applications may need to further process this data to map and identify objects in the user’s physical space. The kind of processing activity that occurs depends on the features a developer wants its application to have. A processing activity that often occurs after a device collects sensor data is [sensor fusion](https://ai.facebook.com/blog/powered-by-ai-oculus-insight/), in which algorithms combine data from various sensors to improve the accuracy of simultaneous localization and mapping (SLAM) and concurrent odometry and mapping (COM) algorithms. [SLAM and COM](https://www.andreasjakl.com/basics-of-ar-slam-simultaneous-localization-and-mapping/) map users’ surrounding areas, including the placement of landmarks or map points, and help determine where the user should be placed in the virtual environment. Some types of XR, including certain MR applications, leverage [computer vision AI systems](https://fpf.org/wp-content/uploads/2021/08/FPF-AIEcosystem-Report-FINAL-Digital.pdf) to [identify and place specific objects](https://manoramajha.medium.com/facing-the-engineering-reality-of-mixed-reality-with-intel-ai-e062711ce876) within an environment. These applications may also use ML models to help determine where to place “dynamic” virtual content—virtual objects that respond to changes in the environment caused by adjustments to the user’s perspective. These mapping and object identification functions may also allow for shared experiences. [For example](https://learn.microsoft.com/en-us/windows/mixed-reality/out-of-scope/case-study-expanding-the-spatial-mapping-capabilities-of-hololens), in a theoretical pet simulation, multiple users could toss a virtual ball against a building wall for a virtual puppy to catch.

While XR devices generally do not send mapping and environmental sensor data to other parties, including other users, there are a few exceptions. For example, raw sensor data may be transmitted to [XR device manufacturers](https://arxiv.org/pdf/2207.13176.pdf) to improve existing device functions, such as the placement and responsiveness of virtual content that users interact with. An XR device may also process and relay users’ location information, such as approximate or precise geolocation data, to enable [shared experiences within the same physical space](https://www.nrexplained.com/tr/26928/uc). For instance, two individuals in a public park could interact with each other’s virtual pets in an AR app, with each player using their own devices that recognize the placement of both the virtual pets and the other player in the park. In other situations, [certain parties can observe processed sensor and other data](https://arxiv.org/pdf/2207.13176.pdf), such as an application developer or an entity controlling the external server that enables an application’s multiplayer functionality. Therefore, the nature of the data, device and application features may affect who can access XR data.

**B. Controller and Gesture-Based Interactions with the Environment**

Some XR technologies gather and process sensor data to enable controller- and gesture-based interactions with physical and virtual content, including other users. Gesture-based controls allow users to interact with and manipulate virtual objects in ways that are more reflective of real-world interactions. Most devices use [IMUs and outward-facing cameras](https://ai.facebook.com/blog/powered-by-ai-oculus-insight/) combined with [infrared (IR) or LED light systems](https://uploadvr.com/how-vr-tracking-works/) to gather data about the controller’s position, such as the controller’s linear acceleration and rotational velocity, as well as optical data about the user’s environment. Some manufacturers are [introducing](https://venturebeat.com/games/meta-quest-pro-vr-headset-for-the-enterprise-debuts-october-25-at-1500/) new data collection systems that overcome other methods’ deficiencies, such as when the [controllers are outside of the cameras’ view](https://www.roadtovr.com/magic-leap-2-controller-camera-inside-out-tracking/). When visual information about a controller’s position becomes unavailable, IMU data may act as a fallback or proxy for determining controller location. For gesture-based controls, devices gather data about the user’s hands through outward-facing cameras.

XR technologies use algorithms and ML models to provide controller- and gesture-based controls. In controller-based systems, algorithms use data about the controller’s position to detect and measure how far away the controllers are from the user’s head-mounted display (HMD). This allows the user’s “hands” to interact with virtual content. For example, MR or VR [maintenance training](https://www.xrtoday.com/mixed-reality/mercedes-benz-adopts-xr-across-canadian-branches/) could allow a mechanic to practice repairing a virtual car engine before performing these actions in the real world. Gesture-based controls utilize [ML models](https://ai.googleblog.com/2019/08/on-device-real-time-hand-tracking-with.html), specifically [deep learning](https://fpf.org/wp-content/uploads/2021/08/FPF-AIEcosystem-Report-FINAL-Digital.pdf), to [construct 3D copies](https://ai.facebook.com/blog/hand-tracking-deep-neural-networks/) of the user’s hands by processing images of their physical-world hands and determining the location of their joints. The 3D copies may be [sent to developers](https://medium.com/@Chengccc/hand-gesture-recognition-technology-brings-real-hand-into-virtual-reality-7b193d3a7173) to enable users to manipulate and interact with virtual and physical objects in applications through pointing, pinching, and other gestures.

**C. Eye Tracking and Authentication**

Eye tracking and, to a lesser extent, authentication power a variety of XR use cases, such as user authentication, optimized graphics, and expressive avatars. An XR device can use data from the user’s eye to authenticate the person using the device, ensuring that the right user profile, with its unique settings, applies during a session. Devices may use inward-facing IR cameras to gather information about the user’s eyes, such as [retina](https://www.theverge.com/2019/2/24/18235460/microsoft-hololens-2-price-specs-mixed-reality-ar-vr-business-work-features-mwc-2019) or [iris data](https://uploadvr.com/vr-killer-app-avatar-telepresence/), to this end. ML models can then use the collected eye data to determine whether the person is who they claim to be.

Now and in the future, XR devices will increasingly feature eye tracking to optimize graphics. Graphics quality can affect a user’s sense of [immersion, presence, and embodiment](https://carrcenter.hks.harvard.edu/files/cchr/files/ccdp_2020-008_brittanheller.pdf) in XR environments. One technology that can enhance graphics in XR environments is [dynamic foveated rendering](https://www.roadtovr.com/nvidia-vrss-2-eye-tracking-foveated-rendering-supersampling/), or eye-tracked [foveated rendering](https://uploadvr.com/quest-pro-foveated-rendering-performance/) (ETFR), which tracks a user’s eyes to reduce the resolution that appears in the peripherals of the [HMD’s display](https://www.gamesradar.com/what-is-foveated-rendering/). This allows the device to display the user’s focal point in high resolution, reduce processing burdens on the device, and lower the chance of motion sickness by addressing a cause of latency. XR devices may also facilitate better graphics by measuring the distance between a user’s pupils or [interpupillary distance](https://www.researchgate.net/publication/356294956_Estimation_of_Inter-Pupillary_Distance_Based_on_Eye_Movements_in_Virtual_Reality_Devices) (IPD), which affects the crispness of the images on the headset display. For example, in a [virtual car showroom](https://venturebeat.com/business/htc-vive-pro-eye-hands-on-gaze-into-vrs-future-with-foveated-rendering/), a device may utilize the above technologies to enhance the detail of the car feature that the user is looking at and ensure that objects appear at the correct scale.

To determine the parts of the HMD display that should be blurred and help focus the lenses, a device may use inward-facing IR cameras to gather [data about the user’s eyes](https://dl.acm.org/doi/10.1145/3306346.3322987). Some XR devices may use ML models, such as deep learning, to process eye data to [predict where a user is looking](https://research.facebook.com/publications/deepfovea-neural-reconstruction-for-foveated-rendering-and-video-compression-using-learned-statistics-of-natural-videos/). These conclusions inform what parts of the display the model blurs. In the future, XR devices may use algorithms to more accurately [measure the distance between a user’s pupils](https://opg.optica.org/oe/fulltext.cfm?uri=oe-30-5-8151&id=469838), further improving the crispness of the graphics that appear on the HMD’s display.

Eye tracking is a subset of a broader category of XR data collection—body tracking. Body tracking captures eye movements (described above), facial expressions, and other body movements, which can help create avatars that reflect a user’s reactions to content and expressions in real-time. Avatars are the person’s representative in a virtual or other artificial environment. Avatars are already featured in popular shared VR experiences, such as [VRChat](https://mashable.com/article/vrchat-antidote-dark-times) and [Horizon Worlds](https://www.telegraph.co.uk/technology/2022/10/08/metaverse-diary-what-like-live-work-shop-inside-internet/), but several factors limit their realism. Today’s avatars typically do not reflect all of a user’s nonverbal responses and may lack certain appendages, [like legs](https://www.cnn.com/2022/02/15/tech/vr-no-legs-explainer/index.html). Going forward, an avatar may mirror a user’s [reactions and expressions](https://venturebeat.com/games/meta-quest-pro-vr-headset-for-the-enterprise-debuts-october-25-at-1500/) in real-time. This will enable more realistic social, professional, and personal interactions. For example, in a [VR comedy club](https://www.nytimes.com/2022/10/07/technology/metaverse-facebook-horizon-worlds.html), a realistic avatar may display facial and other body movements to more effectively deliver or react to a punchline.

To depict a user’s reactions and expressions on their avatar, XR technologies need data about the eyes, face, and other parts of the user’s body. A device may use IMUs and internal- and outward-facing cameras to capture information about the user’s [head and body position, gaze, and facial movements](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9228658/). XR devices may also use microphones to capture audio corresponding with certain facial movements, known as [visemes](https://developer.oculus.com/documentation/unity/audio-ovrlipsync-viseme-reference/), as a proxy for visuals of the user’s mouth when the latter is unavailable. For instance, the sound of laughter may cause an avatar to show behavior associated with the act of laughing.

As with the other functions, body-based insights on XR devices may need to transmit data to other parties, which may use algorithms to process collected data to create expressive avatars. XR devices may transmit data about a user’s avatar, such as gaze and facial expression information to [app developers](https://www.wired.com/story/metas-vr-headset-quest-pro-personal-data-face/). Developers may use ML models, including deep learning, to process information about the user’s eyes and face to detect the face and make conclusions about [where a user is looking](https://www.tobii.com/products/integration/xr-headsets) and the [expression they are making](https://blog.roblox.com/2022/03/real-time-facial-animation-avatars/). For facial movements, a deep learning model may analyze each video frame featuring the user’s face to determine with which expressions their facial movements correspond. These expressions are then displayed on the avatar. Devices may then share the avatar with central [servers](https://www.nrexplained.com/tr/26928/uc) so that other users can view and interact with the avatar.

In addition to avatar creation and operation, future XR technologies may monitor gaze and pupil dilation, motion data, and other information derived from the user’s body to generate behavioral insights. XR tech may be capable of using sensor data that is generated in response to stimuli and interactions with content to [make inferences](https://carrcenter.hks.harvard.edu/files/cchr/files/ccdp_2020-008_brittanheller.pdf) about user interests, as well as their physical, mental, and emotional conditions. When combined with information processed by other sensors, such as brain-computer interfaces (BCIs), these body-derived data points could contribute to the creation of more [granular individual profiles and insights into the user’s health](https://fpf.org/wp-content/uploads/2021/04/FPF-ARVR-Report-4.16.21-Digital.pdf). In a medical XR application, for example, doctors could use gaze tracking to diagnose certain [medical conditions](https://fpf.org/wp-content/uploads/2021/04/FPF-ARVR-Report-4.16.21-Digital.pdf). However, other parties may use the functions to learn about other highly sensitive information, such as a user’s [sexual orientation](https://fpf.org/wp-content/uploads/2021/04/FPF-ARVR-Report-4.16.21-Digital.pdf), which could harm individuals.

### **III. Conclusio**n

XR technologies often rely on large volumes and varieties of data to power device and application functions. Devices often feature several sensors to gather this data, such as outward-facing cameras and IMUs. To enable different kinds of XR use cases, including shared experiences, devices may utilize ML models that process data about the user and their environment and transmit this data to other parties. While the collection, processing, and transmission of this data may be integral to immersive XR experiences, it can also create privacy and data protection risks for users and bystanders. The next blog post analyzes some of these risks.

**Read the next blog post in the series:** [Privacy and Data Protection Risks to Users and Bystanders](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-privacy-and-data-protection-risks-and-mitigation-strategies/)

## Explore

## FPF releases report on Emerging Trends for Data Protection Enforcement in Latin America

## Emergent Aging, Caregiving, and AgeTech Data Protection and AI Legislation in 2026

## Legislative Restrictions for Chatbots in Mental Health Treatment Contexts

## FPF Releases Third Annual Report on the State Comprehensive Privacy Law Landscape

## The Next Decade of Data Protection: Insights from the 10th edition of the Brussels Privacy Symposium

## FPF Launches Roundtable Series on Agentic AI, Privacy, and PETs

## Bridging State Aging Plans and AgeTech Development

## FPF Submits Comments to Inform Colorado Automated Decision-Making (ADM) Act Rulemaking

## Back in the Chat: California and New York Take Diverging Paths in Second Wave of Chatbot Regulations

## Bringing Privacy, Safety, and Well-being Together at FPF

#### Dates

#### Content Types

#### Issues

#### Topics

#### FPF Staff

#### Guest Authors

## Posts by Daniel and Jameson Spivack

[View More](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/)

## Links found in the captured text

*Every link in the article, in order. The sources a reporter linked are part of the record.*

1. [here](https://fpf.org/wp-content/uploads/2022/10/XR-Infographic-Screen-reader-friendly-version.pdf)
2. [large volumes and varieties of data](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4202913)
3. [less immersive](https://standards.ieee.org/wp-content/uploads/import/governance/iccom/extended-reality-anonymity-privacy.pdf)
4. [map](https://ai.facebook.com/blog/powered-by-ai-oculus-insight/)
5. [find objects](https://venturebeat.com/games/meta-quest-pro-vr-headset-for-the-enterprise-debuts-october-25-at-1500/)
6. [microphones](https://resources.magicleap.com/en-us/privacy/privacy-policy)
7. [inertial measurement units](https://www.theverge.com/2022/5/5/23058193/microsoft-hololens-moving-platform-cars-boats-vehicles-volkswagen-driving-hud)
8. [data proxy or fallback](https://www.andreasjakl.com/basics-of-ar-slam-simultaneous-localization-and-mapping/)
9. [may use an AI system](https://www.youtube.com/watch?v=S0fEh4UdtT8)
10. [computer vision AI systems](https://fpf.org/wp-content/uploads/2021/08/FPF-AIEcosystem-Report-FINAL-Digital.pdf)
11. [identify and place specific objects](https://manoramajha.medium.com/facing-the-engineering-reality-of-mixed-reality-with-intel-ai-e062711ce876)
12. [For example](https://learn.microsoft.com/en-us/windows/mixed-reality/out-of-scope/case-study-expanding-the-spatial-mapping-capabilities-of-hololens)
13. [XR device manufacturers](https://arxiv.org/pdf/2207.13176.pdf)
14. [shared experiences within the same physical space](https://www.nrexplained.com/tr/26928/uc)
15. [infrared (IR) or LED light systems](https://uploadvr.com/how-vr-tracking-works/)
16. [controllers are outside of the cameras’ view](https://www.roadtovr.com/magic-leap-2-controller-camera-inside-out-tracking/)
17. [maintenance training](https://www.xrtoday.com/mixed-reality/mercedes-benz-adopts-xr-across-canadian-branches/)
18. [ML models](https://ai.googleblog.com/2019/08/on-device-real-time-hand-tracking-with.html)
19. [construct 3D copies](https://ai.facebook.com/blog/hand-tracking-deep-neural-networks/)
20. [sent to developers](https://medium.com/@Chengccc/hand-gesture-recognition-technology-brings-real-hand-into-virtual-reality-7b193d3a7173)
21. [retina](https://www.theverge.com/2019/2/24/18235460/microsoft-hololens-2-price-specs-mixed-reality-ar-vr-business-work-features-mwc-2019)
22. [iris data](https://uploadvr.com/vr-killer-app-avatar-telepresence/)
23. [immersion, presence, and embodiment](https://carrcenter.hks.harvard.edu/files/cchr/files/ccdp_2020-008_brittanheller.pdf)
24. [dynamic foveated rendering](https://www.roadtovr.com/nvidia-vrss-2-eye-tracking-foveated-rendering-supersampling/)
25. [foveated rendering](https://uploadvr.com/quest-pro-foveated-rendering-performance/)
26. [HMD’s display](https://www.gamesradar.com/what-is-foveated-rendering/)
27. [interpupillary distance](https://www.researchgate.net/publication/356294956_Estimation_of_Inter-Pupillary_Distance_Based_on_Eye_Movements_in_Virtual_Reality_Devices)
28. [virtual car showroom](https://venturebeat.com/business/htc-vive-pro-eye-hands-on-gaze-into-vrs-future-with-foveated-rendering/)
29. [data about the user’s eyes](https://dl.acm.org/doi/10.1145/3306346.3322987)
30. [predict where a user is looking](https://research.facebook.com/publications/deepfovea-neural-reconstruction-for-foveated-rendering-and-video-compression-using-learned-statistics-of-natural-videos/)
31. [measure the distance between a user’s pupils](https://opg.optica.org/oe/fulltext.cfm?uri=oe-30-5-8151&id=469838)
32. [VRChat](https://mashable.com/article/vrchat-antidote-dark-times)
33. [Horizon Worlds](https://www.telegraph.co.uk/technology/2022/10/08/metaverse-diary-what-like-live-work-shop-inside-internet/)
34. [like legs](https://www.cnn.com/2022/02/15/tech/vr-no-legs-explainer/index.html)
35. [VR comedy club](https://www.nytimes.com/2022/10/07/technology/metaverse-facebook-horizon-worlds.html)
36. [head and body position, gaze, and facial movements](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9228658/)
37. [visemes](https://developer.oculus.com/documentation/unity/audio-ovrlipsync-viseme-reference/)
38. [app developers](https://www.wired.com/story/metas-vr-headset-quest-pro-personal-data-face/)
39. [where a user is looking](https://www.tobii.com/products/integration/xr-headsets)
40. [expression they are making](https://blog.roblox.com/2022/03/real-time-facial-animation-avatars/)
41. [granular individual profiles and insights into the user’s health](https://fpf.org/wp-content/uploads/2021/04/FPF-ARVR-Report-4.16.21-Digital.pdf)
42. [Privacy and Data Protection Risks to Users and Bystanders](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-privacy-and-data-protection-risks-and-mitigation-strategies/)
43. [View More](https://fpf.org/blog/understanding-extended-reality-technology-data-flows-xr-functions/)

## Images in the article

*Listed, not copied: each image's address, its description and its caption as published. Not part of the fingerprint.*

1. [https://fpf.org/wp-content/uploads/2022/10/XR_SharedX_MAIN@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_SharedX_MAIN@2x.png). Description: xr sharedx main@2x
2. [https://fpf.org/wp-content/uploads/2022/10/XR_Asset_Data_2@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_Asset_Data_2@2x.png). Description: xr asset data 2@2x
3. [https://fpf.org/wp-content/uploads/2022/10/XR_Asset_EnhanceGraphics_2@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_Asset_EnhanceGraphics_2@2x.png). Description: xr asset enhancegraphics 2@2x
4. [https://fpf.org/wp-content/uploads/2022/10/XR_UserAuthentication_MAIN@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_UserAuthentication_MAIN@2x.png). Description: xr userauthentication main@2x
5. [https://fpf.org/wp-content/uploads/2022/10/XR_EnhanceGraphics_MAIN@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_EnhanceGraphics_MAIN@2x.png). Description: xr enhancegraphics main@2x
6. [https://fpf.org/wp-content/uploads/2022/10/XR_ExpressiveAvatars_MAIN@2x.png](https://fpf.org/wp-content/uploads/2022/10/XR_ExpressiveAvatars_MAIN@2x.png). Description: xr expressiveavatars main@2x
7. [https://fpf.org/wp-content/uploads/2022/10/XR_BehavioralInsights_MAIN@2x-237x300.png](https://fpf.org/wp-content/uploads/2022/10/XR_BehavioralInsights_MAIN@2x-237x300.png). Description: xr behavioralinsights main@2x
8. [https://fpf.org/wp-content/uploads/2026/10/shutterstock_2710076035-300x193.jpg](https://fpf.org/wp-content/uploads/2026/10/shutterstock_2710076035-300x193.jpg). Description: glowing,data,particles,dynamically,assemble,a,3d,cube,abstract,digital
9. [https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg](https://fpf.org/wp-content/uploads/2026/09/shutterstock_2590406997-scaled-e1790611501286-300x135.jpg). Description: abstract,digital,technology.,connecting,line,and,dot.,artificial,intelligence,vector
10. [https://fpf.org/wp-content/uploads/2026/08/shutterstock_2742037539-300x169.jpg](https://fpf.org/wp-content/uploads/2026/08/shutterstock_2742037539-300x169.jpg). Description: technology,background,abstract,science,big,data,analysing,neural,network,artificial

## Change log

- **2026-12-17:** captured.

---

## Critical Disclaimer on Transcripts and Accusations

Transcripts and statements recorded in this archive are external communications and do NOT represent the author's beliefs, views, or intent. Nothing here accuses, blames, or alleges malfeasance by any named person, company, or government body, and all of this information requires independent verification.

The full Critical Disclaimer, copyright and terms are in meta/IS_META_terms.md, and at https://www.invisibleships.com/disclaimer.
