---
layout: post
title: "Putting On The Masks: Emulating Threat Actors"
image: /assets/images/Unmasking-the-Global-Cyber-Threat.png
---

![Putting On The Masks Header Image]({{ "/assets/images/Unmasking-the-Global-Cyber-Threat.png" | relative_url }})

## Introduction

Threat actors are advanced and complicated. Their Tactics, Techniques and Procedures (TTPs) often differ between groups, each having its own modus operandi. For red teamers, studying threat actors offers more than just intelligence. It provides a way to emulate real adversary behaviour and bring realism into operations. It also serves as a valuable resource for threat intelligence researchers and blue team professionals looking to identify and understand behaviours associated with specific threat groups.

I have been building a collection of threat actor profiles, detailing their TTPs across a range of backgrounds. This collection draws on a mixture of cybercrime forums, leaks from the threat groups, my own independent research and attribution from other researchers.

---

## Disclaimer

This project is intended for research and education. I do not endorse or support any malicious actions using the information. 

Please note that correlating TTPs is never a 100% accurate reflection of real-world operations within threat groups. The only way to obtain that level of intelligence with certainty would be through direct access to the threat actors themselves, alongside continuous and regular updates.

---

## Red Teaming Pains 

One challenge in red teaming is avoiding stagnation. It is easy to fall into familiar playbooks and repeat these across multiple business sectors.

Many red team exercises are not tailored closely enough to the client's sector. A financial services organisation operating in the US, for example, may face very different threat groups from a public sector body in Japan. Yet engagements can still rely on generic TTPs that do not reflect those realities. 

When emulation does not align with sector-specific threats, opportunities for meaningful testing can be missed.

Advanced threat groups do not operate using only generic TTPs. They typically utilise highly developed tactics and do not scattershot their techniques across victims. Therefore, neither should red team engagements.

---

## The Groups

This collection of threat actor profiles was built as a practical guide for operators who want to stay close to genuine adversary tradecraft. By "adopting the masks" of threat actors actors, red teams can draw from known tactics, techniques and procedures to shape more authentic emulation. While many threat groups' tactics may fall outside the boundaries of the Computer Misuse Act (CMA), such as intentionally causing disruption, these guides are designed to help red teamers understand how to approach targets and replicate real-world threat group tactics as closely as possible within the boundaries of an authorised engagement and law.

The goal is not imitation for the sake of it. It is about understanding behaviour, decision-making and operational patterns, then using that knowledge to strengthen offensive simulation.

The following groups are included in this research:

* **GhostSec:** A sophisticated hacktivist group initially formed in 2015 as an offshoot of the Anonymous hacktivist group. It was established to disrupt ISIS-related online propaganda and formed a hacking collective known as "The Five Families", which includes ThreatSec, Stormous, Blackforums, SiegedSec and GhostSec.

* **Conti:** A Russian-speaking Ransomware-as-a-Service (RaaS) operation that first appeared in 2020. It is believed to have been operated by a gang of cybercriminals based in Russia and is notorious for aggressive attacks against a broad range of public and private organisations.

* **Bassterlord:** The alias of Ivan Kondratiev (also spelled Kondratyev), a Russian national and high-profile cybercriminal. He is specifically known as an Initial Access Broker (IAB) and a key affiliate of several major ransomware gangs, most notably LockBit. Bassterlord authored multiple "guides" volumes providing guidance for aspiring IABs on establishing infrastructure and gaining network access ahead of ransomware deployment. The guides were reportedly sold for approximately $10,000 before later being leaked publicly.

* **BlackBasta:** A Russia-originating ransomware group that operated from approximately April 2022 to February 2025. It is assessed with high confidence to be an offshoot of the Conti ransomware group. The group's primary motivation is financial gain. However, there is clear evidence of a strong inclination towards targeting specific nations, particularly the United States, while deliberately avoiding others. This selective targeting suggests the presence of an underlying political agenda.

* **KillNet:** A pro-Russian hacktivist group involved in hacktivism and other hacking operations. The group gained notoriety during the first month of the Russia-Ukraine conflict, when it began a widespread, although relatively unsophisticated, campaign of distributed denial-of-service (DDoS) attacks, political rhetoric and misinformation.

* **Anxum (i-SOON):** Shanghai Anxun Information Technology (Anxun, also known as i-SOON) became the subject of a significant information leak, exposing details of the organisation's operations and activities. The leaked data linked the organisation to China's Ministry of Public Security (MPS), highlighting its role in providing offensive cyber capabilities and technical services to Chinese state-sponsored operations. Furthermore, the leak exposed internal documents, employee communications, operational tooling and details of overseas targeting. The material revealed a range of capabilities, including network exploitation, surveillance, social media intelligence (SOCMINT), data collection and automated penetration testing platforms, offering valuable insight into China's commercial cyber-espionage ecosystem.

* **Scattered Spider:** Also tracked as UNC3944, Octo Tempest and Muddled Libra, this is a financially motivated cybercrime group primarily associated with identity-centric intrusions, help-desk social engineering and rapid privilege escalation in cloud environments. The group is composed largely of native English speakers and has been linked to high-profile breaches affecting the technology, telecommunications, hospitality and gaming sectors.

---

## Threat Actor Profiles

You can access the full collection through my Notion page:

[View Threat Actor Profiles](https://app.notion.com/p/Threat-Actor-Profiles-77425678caa882b3b425816fe9b62e42)

---

## Thanks

Thanks for reading! I hope you found the research interesting and informative.
