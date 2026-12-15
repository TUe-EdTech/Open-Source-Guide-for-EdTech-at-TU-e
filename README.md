# Open Source Guide for EdTech at TU/e

*A Guide to License Selection and Open-Sourcing Educational Technology at Eindhoven University of Technology*

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

![TU/e EdTech Banner](https://github.com/TUe-EdTech/.github/blob/faae459712a48d86a59830d8c7171e06ab1b3b83/images/bcvzpxvjxeikgmx1z3d9tq.jpg)<br>
*©Bart van Overbeeke Photography*

<a href="https://drive.tue.nl/drive/" target="_blank">
  <img src="https://github.com/TUe-EdTech/.github/raw/f27eb4e67b6898fea70b6fecc71c59c86aea14b4/images/DRIVE%20Logo%20Rectangle.png" alt="Image Alt" height="30em" />
</a>

---

## **TL;DR** – Open-sourcing your EdTech at Eindhoven University of Technology

You have developed Educational Technology (EdTech) at TU/e and are considering next steps. Open sourcing can be a good option, but it is not a default choice and not always the right one. This guide helps you decide if, when and how to open source your EdTech, and where to get support at TU/e. Use it before, during or after developing your EdTech.

'Open source' means making your source code publicly available under a license that defines how others may use, adapt and share it. Done well, it enables collaboration between institutions, reduces duplicate development and strengthens digital autonomy by preventing vendor lock-in. But it is not easily undone: the rights you grant in a published release cannot be withdrawn, publication is a public disclosure that destroys the novelty of any invention embodied in it that has not yet been filed, and an open source project needs ongoing maintenance and governance. Your license choice also affects future collaboration and commercialization. Some steps must be taken before publication because they cannot be done afterwards, in particular securing any patent rights and removing personal data and credentials from the repository and its history. Alternatives such as restricted sharing, source-available licensing or commercialization may suit your project better.

Because software owned by TU/e cannot validly be licensed by an individual staff member on the university's behalf, publishing is not a decision the project team can take alone: the permission must come from the university. For most projects, this does not mean an extensive process. Chapter 7 contains a self-check with six conditions, covering among others the absence of any commercialization or spin-off route, TU/e funding, TU/e control of all rights, no patentable invention, publishable third-party components and a clean repository. If you can confirm all six with certainty and note down how you verified each one, you may publish without separate project-specific permission from the Knowledge Transfer Office (KTO). If any condition fails, or you are unsure, contact the KTO IP experts at IP-kto@tue.nl before you publish. The decision-support tool in chapter 5 helps you choose a license, and chapters 4 to 6 cover licensing and maintenance in depth. This guide is general information; it is not advice on any specific project.

**Reviewed by:** Corno Vromans (SURF); Joost Gabriels (M&CS, TU/e); Stephanie Gonzalez Riedel (BMT, TU/e); Ludo van Meeuwen (GA, TU/e); Lucas Tang (KTO, TU/e); Irina Kulizhnikova (KTO, TU/e); Penrose Law. <br><br>

> [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) <br>
> **This publication is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.**  
> When using (parts of) this work, the following reference should be cited:  
> **Aarts, K., Langens, I., Wolf, D. (2026). Open Source Guide for EdTech at TU/e: A Guide to License Selection and Open‑Sourcing Educational Technology at TU/e. Eindhoven University of Technology.**

<br>


## Table of Contents

1. [Background & Introduction](#background--introduction)
2. [What is open source software?](#what-is-open-source-software)
3. [When and why open source your EdTech?](#when-and-why-open-source-your-edtech)
    - [Benefits and considerations of open source](#benefits-and-considerations-of-open-source)
4. [Software licenses: The key mechanism behind open source](#software-licenses-the-key-mechanism-behind-open-source)
    - [Copyleft and license compatibility](#copyleft-and-license-compatibility)
    - [Source-available Licensing](#source-available-licensing)
    - [Popular open source licenses](#popular-open-source-licenses)
5. [Decision-support tool for open-sourcing EdTech at TU/e](#decision-support-tool-for-open-sourcing-edtech-at-tue)
6. [Managing and sustaining open source software](#managing-and-sustaining-open-source-software)
    - [Maintaining an open source project](#maintaining-an-open-source-project)
    - [Leadership and governance in open source projects](#leadership-and-governance-in-open-source-projects)
7. [How to open source your EdTech at TU/e](#how-to-open-source-your-edtech-at-tue)
    - [Self-check: can you open source your software on your own?](#self-check-can-you-open-source-your-software-on-your-own)
    - [Preparing your release](#preparing-your-release)
8. [FAQ](#faq)
9. [Resources](#resources)
10. [Glossary](#glossary)

---
<br>

## Background & Introduction

Within DRIVE, TU/e’s innovation in education program, Educational Technologies (EdTech) are developed by TU/e educators to innovate and support teaching and learning. Within this framework, EdTech refers to software-based technology that enhances educational experiences, including serious games, learning platforms, and AI feedback tools. At the end of these pilots, teachers are often faced with practical questions such as: *Should I keep maintaining this piece of software myself? Should others be allowed to use it? Is commercialization an option? Or should I stop this EdTech project altogether? Who can help me make this decision?* This framework is written for educators in this situation. It does not assume prior knowledge of open source software, licensing, or software governance, and it does not assume that open sourcing is the desired outcome.

In this context, EdTech is often developed by educators or project teams for a specific course or pilot but may also be relevant for reuse or further development beyond their original setting. Open sourcing this software means (within the scope of this document, focusing on software) making the underlying code available so that other educators, institutions, or developers can use, adapt, or improve it in different contexts. This allows others to build on the software, but how they may do so depends on the license you choose, which defines the conditions of use and whether commercial use is permitted.

Releasing your software under an open source license can create opportunities for collaboration, reuse, and shared development between educational institutions. At the same time, it introduces important considerations related to licensing, governance, maintenance, and long-term sustainability. One of the biggest benefits is that open source can reduce dependence on a single vendor and make switching service providers easier.

This document is intended to help you (likely an educator at TU/e) to make informed, context-dependent decisions about open-sourcing your EdTech. It explains what open source means, how software licenses work, and the educational, legal, and organizational considerations to keep in mind, while also pointing you to the right people within TU/e for support.


<br>


## What is open source software?

Open source software is software for which the source code is publicly available and can be used, studied, modified, and redistributed under a software license. The concept is closely related to “free software”, where “free” refers to freedom rather than price. The Free Software Foundation defines four essential freedoms: (i) the freedom to use the software for any purpose, (ii) the freedom to study how the software works and modify the source code of the software, (iii) the freedom to redistribute copies of the software, and (iv) the freedom to distribute copies of your modified software versions to others[^1]. These freedoms together form the foundation of what distinguishes open-source software from proprietary software (‘closed’ software; usually paid), as they enable users not only to access the software, but also to actively engage with and improve it.

For licensing purposes, the operative definition is the Open Source Definition maintained by the Open Source Initiative (OSI)[^2], which is the most widely accepted standard for open-source software. It sets out ten criteria a license must satisfy before software may be called open source:

1. **Free Redistribution:** the license shall not restrict any party from selling or giving away the software as a component of an aggregate software distribution containing programs from several different sources. The license shall not require a royalty or other fee for such sale.
2. **Source Code:** the program must include source code and must allow distribution in source code as well as compiled form.
3. **Derived Works:** the license must allow modifications and derived works and must allow them to be distributed under the same terms as the license of the original software.
4. **Integrity of the author’s source code:** the license may restrict source-code from being distributed in modified form only if the license allows the distribution of ‘patch files’ with the source code. The license must explicitly permit distribution of software built from modified source code.
5. **No discrimination against persons or groups**
6. **No Discrimination against fields of endeavour:** the license must not restrict anyone from making use of the program in a specific field.
7. **Distribution of License:** the license rights must apply to all to whom the software is redistributed without the need for execution of an additional license by those parties.
8. **License must not be specific to a product:**
9. **License must not restrict other software:** license must not place restrictions on other software that is distributed along with the OSS.
10. **License must be technology-neutral**

If you want your EdTech to be open source, choose an OSI-approved license.

Importantly, open source software remains protected by copyright, despite the freedoms it grants to users. The owner (in most cases TU/e, check [KTO policy on IPR](https://assets.w3.tue.nl/w/fileadmin/KTO/20251023%20TUe%20Policy%20on%20Intellectual%20Property%20created%20by%20TUe%20Staff%20Members.pdf)) retains ownership but grants permissions through a license that defines how others may use the software, granting freedom to use, modify and redistribute the software on terms depicted in the license. These licenses determine how others are able to use, adapt, and share the software, and therefore play a crucial role in shaping how collaboration and reuse takes place within open-source projects. This means that open source does not imply a lack of control, but rather a structured way of granting permissions to others under clearly defined conditions.

Well-known examples of open-source software used in education include Linux operating systems, most Python libraries, the Moodle learning management system, the R statistical computing environment, and the Git version-control system. These examples illustrate that open source is not limited to experimental or niche EdTech, but forms part of the core digital infrastructure of universities. In universities, such software tools often support teaching and learning, data analysis, research collaboration, and software development, and are typically maintained by international open-source communities rather than by individual institutions.

This also shows that the ‘core digital infrastructure’ argument rests largely on copyleft software.

Open source software plays an increasing role in the public sector, including but not limited to higher education institutions such as universities as open source software can increase autonomy by preventing vendor lock-in and increasing ways of collaborating with other entities around this software. Government initiatives like opensourcewerken.nl[^3] highlight open source to promote transparency, organizational collaboration, and reuse of publicly funded software. Recent EU and Dutch policies, including the Interoperable Europe Act[^4], European Open Digital Ecosystems[^5] and Open Overheid[^6], demonstrate support for open source by both the EU and Dutch government. Together, these developments show that open source is increasingly viewed as a strategic approach to strengthening digital autonomy and collaboration within the public sector, especially within the EU.


<br>


## When and why open source your EdTech?

Before deciding to release an educational software project as open source, it is essential to reflect on both the short‑term and long‑term goals of the project. Open sourcing software is not a neutral or easily reversible step. Once source code has been published under an open‑source license, that specific version of the codebase will remain available under that license indefinitely. While future versions may follow a different path, previously released code cannot be “taken back” or relicensed unilaterally.

The distinction to hold on to is that first, the license granted on a version that has already been published cannot be withdrawn: anyone who received that version keeps their rights under it, and those rights include not only continuing to use the software but redistributing it, forking it and developing the fork indefinitely. That is the part that is genuinely irreversible, the code stays permanently available to everyone.

Second, whether you can change the license going forward depends on who owns the rights. If TU/e owns or controls all rights in the codebase, TU/e can release future versions under a different license, and license the same code commercially in parallel, this is known as “dual licensing”, and it is the standard way a university keeps a paid route open alongside an open source release. In this context ‘all rights’ means all of them, including the third-party components you redistribute: if the software links a copyleft library TU/e does not own, TU/e cannot grant a proprietary license over the combined work.

What blocks a license change in practice is external contributions. Each contributor holds copyright in their own contribution, so relicensing needs the agreement of every one of them, which, for a project with any real community, is not achievable. This is why projects that want to keep a commercial option open require a Contributor License Agreement (CLA), or at minimum an inbound license such as MIT or Apache 2.0 that permits sublicensing. Preferably choose the license at the start, and decide at the same time how contributions will be licensed to TU/e.

Open source can be a powerful tool to increase adoption, collaboration, and transparency. However, simply releasing software as open source does not automatically guarantee these outcomes. Open sourcing is a means to enable broader engagement through an active community of users, contributors and maintainers[^7]. Realizing its full benefits requires proactive community building, thoughtful documentation, and ongoing support and maintenance.

The license you choose also has implications for governance, maintenance, intellectual property, and possible future commercialization. Governance refers to the way responsibilities and decision-making are organized around the software project, such as who reviews contributions, manages updates, and determines the future direction of the project. These implications extend beyond the initial project phase and may affect the sustainability and strategic positioning of the EdTech in the years that follow.

Note that **open source is not the only way to share educational software**. Depending on your project’s goals, other sharing models may be more suitable. For example, you could:

- Share source code under restricted or institutional agreements (e.g., bilateral or consortium-based collaboration);
- Release the software as source-available (readable but not freely reusable or redistributable);
- Commercialize the software under a proprietary license with help of TU/e’s KTO Business Developers if your software is commercially viable. Check [https://www.tue.nl/impact/knowledge-valorization](https://www.tue.nl/impact/knowledge-valorization) for more information.

### Benefits and considerations of open source

Open sourcing educational technologies is particularly effective when your project’s goals align with its benefits. Consider open sourcing your EdTech if you aim to:

- **Simplify collaboration with other institutions**, reducing procurement and licensing barriers;
- **Prioritize flexibility and customization**, allowing educators to adapt the software to their needs;
- **Foster community-driven development**, enabling collective innovation and improvements (e.g., through a consortium);
- **Reduce reliance on proprietary tools**, offering a ‘free’ alternative to proprietary solutions, increasing the autonomy of educational institutions.

Open sourcing works best when your EdTech is mature enough for others to use independently, its intended use is clear, and your future ambitions (e.g., workload, commercialization) support sustained community engagement. Success depends on proactive community building, clear documentation, and ongoing support.

Open sourcing your EdTech also comes with responsibilities. While open sourcing can unlock collaboration, transparency, and broader adoption, it also introduces ongoing obligations. Without sufficient maintenance capacity, documentation, or support structures, open sourcing may create additional workload rather than long-term benefits. You’ll need to:

- **Review and integrate contributions** from external users, which requires time and expertise;
- **Address issues and bugs** reported by the community, ensuring the software remains functional and secure;
- **Update dependencies** to maintain compatibility with evolving technical environments;
- **Provide clear documentation** to help new users and contributors understand and engage with the project;
- **Establish governance** to define roles, decision-making processes, and long-term sustainability.

Ask yourself the question: *Is open sourcing the right choice for this project, at this moment, given its intended use, dependencies, and future ambitions?*


<br>


## Software licenses: The key mechanism behind open source

Open source is not defined by making software publicly available alone, but by the license under which the software is released. **A software license is a legal instrument that specifies what others are allowed to do with the source code**, and under which conditions. While the copyright owner of the software remains with the owner (in most cases TU/e, see [KTO policy on IPR](https://assets.w3.tue.nl/w/fileadmin/KTO/20251023%20TUe%20Policy%20on%20Intellectual%20Property%20created%20by%20TUe%20Staff%20Members.pdf)), the license determines how others may use, modify, redistribute, and build upon the software. In practice, a license translates abstract ideas on the openness of your software into concrete rights and obligations for others.

Because licenses determine how software may be used and shared, choosing a license becomes one of the most important strategic decisions when open sourcing EdTech. Different licenses can encourage collaboration, restrict commercial reuse, affect whether software can be combined with other tools and platforms and determine future applications of your EdTech.

To better understand what a software license controls in practice, the table below (Table 1 – license dimensions) provides an overview of the key dimensions that are typically defined within a license, and why these are particularly relevant in the context of TU/e EdTech. This helps you to translate legal concepts into practical considerations for your project.

### License Dimensions

*Table 1 - license dimensions*

| **Dimension**                       | **What the license determines**                                                                          | **Why this matters for TU/e EdTech**                                                                               |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Use**                             | Whether others may use the software for any purpose (including education, research, and commercial use). | Affects whether your software can be adopted by others, used in joint projects, or embedded in external platforms. |
| **Modification**                    | Whether users are allowed to change the source code and create derivative works.                         | Determines whether others can adapt your software to their educational context and/or contribute improvements.     |
| **Redistribution**                  | Whether modified or unmodified versions may be shared further, and under which conditions.               | Influences how improvements circulate across institutions and whether TU/e benefits from shared development.       |
| **Attribution**                     | Whether and how original authors must be credited.                                                       | Relevant for recognition, transparency, and institutional visibility.                                              |
| **Combination with other software** | Whether the code may be combined with proprietary or differently licensed components.                    | Important for integration into existing educational platforms (e.g. Canvas) or mixed (open/closed) ecosystems.     |
| **Commercial use**                  | Whether the software may be used in commercial products or services.                                    | Directly impacts valorisation routes, partnerships, and future commercialization options.                          |

The amount of freedom others get on these dimensions is determined by the type of license you assign to your software. There are several licenses to choose from which cover most needs. These licenses differ in how strongly they protect openness, how easily they can be integrated with other software, and whether they allow commercial reuse. The most popular open source licenses are described in the table at the end of this chapter.

### Copyleft and license compatibility

Open-source software is protected by copyright law, which defines how the software can be used, modified, and shared. *Copyleft*, a play on the word ‘copyright’, is a way of using copyright law to ensure that the freedoms of open-source software are preserved in future versions and adaptations of that software passed on to others.

Copyleft licenses require that if you distribute any modifications or derivative works of the software those works must be released under the same open-source terms. This ensures that the software remains freely available and open, also when changes to the software are made. The strength of copyleft varies: some licenses (called permissive) impose minimal restrictions, while others (strong copyleft) require that all derivative works remain open source. The position of a license on this spectrum affects how easily the software can be reused, integrated, or adopted by others.

*Table 2 - permissive and copyleft licenses*

| **Type of license**                   | **Description**                                                                                                                                                                                           | **Motivation**                                                                                 | **Drawback**                                                                                          |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Permissive licenses** (no copyleft) | Permissive licenses impose minimal restrictions. They allow others to reuse, modify, and redistribute the code under any license, including proprietary ones.                                             | Maximizing adoption, encouraging industry use, and reducing legal friction.                    | Contributions and improvements may not be shared back with the community.                             |
| **Weak copyleft licenses**            | Weak copyleft requires that modifications to the original code itself remain open source under the same license but allows the code to be combined with proprietary components under certain conditions. | Balancing openness with flexibility, enabling use in mixed (open + closed) environments.       | Can introduce complexity in determining what counts as a derivative work versus a separate component. |
| **Strong copyleft licenses**          | Strong copyleft requires that any software incorporating the licensed code must be released entirely under the same license when distributed.                                                             | Ensuring that all derivative and combined works remain open, fostering a fully open ecosystem. | May discourage commercial adoption or integration with proprietary systems.                           |

Strong copyleft licenses are often associated with a “viral” effect. Because they require the combined work to be conveyed under the same terms, any project that incorporates such code must also adopt the same license. In some cases, this is a deliberate and desirable outcome. It guarantees that the software and any improvements made to it remain open and accessible to the community. This can support long-term collaboration, transparency, and promotes the ideology of global innovation.

However, this same characteristic can act as a barrier. Organizations may avoid strong copyleft software if it conflicts with their business models, especially when they rely on proprietary components or wish to retain exclusive control over parts of their codebase. For educational software projects, this may also affect whether external partners or companies are willing to collaborate on further development. As an example, a company that distributes a product containing proprietary components generally cannot incorporate strong copyleft code into that same program, because it would then have to license the whole program under the copyleft terms. Conversely, a codebase that already uses strong copyleft software is restricted in usage of other software with proprietary licenses, or non-compatible open-source licenses.

This problem may cause users to be less likely to use software licensed under a strong copyleft license to prevent limitations on future expansion or integration with other software. For this reason, reviewing software dependencies and their licenses early in development is important. Discovering incompatibilities late in a project may require replacing dependencies, changing architectural choices, or reconsidering the intended license entirely.

### Source-available Licensing

Whilst not truly open-source, source-available licensing offers a compromise between open-source and proprietary licensing. Source-available licenses are deployed like open source licenses with at least one restriction, such as making the software only free to use for certain users. Common restrictions include limiting use to non-commercial or academic purposes, or prohibiting redistribution entirely. Unlike open-source licenses, source-available licenses do not grant users the full freedoms to freely use, study, modify, and share the software. These licenses are case-specific and thus often custom-written to suit the project needs.[^8]

An example of such licensing is FSL (Functional Source License), a license that allows developers to publicly share source code while restricting, for a limited period, uses that compete with the licensor’s own offering (a ‘Competing Use’). Other commercial use is permitted. Two years after releasing under FSL, the license converts to a permissive open source license such as Apache 2.0 or MIT at the licensor’s choice. The Business Source License 1.1 (BUSL) works along the same lines but with a configurable change date of up to four years.

This approach lets you retain control over how your work is used, ensuring it stays within academic or non-profit contexts. However, it may limit adoption, as potential users must accept your terms, enforcement can be challenging and drafting a source-available license typically costs a lot of time. It also means the software is not open source, so it will not satisfy funder or policy requirements that call for open source, and it cannot be published as an ‘open source’ TU/e release.

### Popular open source licenses

Building on the license dimensions and copyleft considerations discussed above, the table below shows a selection of popular open source licenses. These licenses represent a broad spectrum of permissiveness, ranging from permissive to strong copyleft, and are commonly adopted in open source EdTech. The table details each license’s copyleft approach, attribution requirements, and specific benefits for EdTech applications.

*Table 3 – popular open source licenses*

| **License**          | **EdTech benefits**                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **MIT**[^9]          | Allows anyone to use, modify and share your work on one condition: the copyright notice and the license text must be retained. Best for broad adoption, course tools, small components and anything an educator will maintain alone; it is the most widely understood license, the easiest to comply with, and compatible with everything. |
| **BSD-3-Clause**[^10] | Like MIT but prevents others from using TU/e’s name to promote their version. So, to clarify: a company can fork a TU/e tool and market it as “built on TU/e technology” under MIT; under BSD-3 the company would need written permission of TU/e. |
| **Apache 2.0**[^11]  | Like MIT/BSD, but includes patent protection (Section 3, terminating if the licensee brings patent litigation) and requires that modified files be marked, and any notice file be passed on (Section 4). Preferred where the project is substantial, expects contributions from outside TU/e or from companies, has any patent dimension, or where protecting the TU/e name matters. |
| **MPL 2.0**[^12]     | Allows integration with proprietary software, but modified source files must stay open source.       |
| **LGPLv3**[^13]      | Allows your library to be linked into proprietary software, but improvements to the library itself must stay under the LGPL and the recipient must be able to relink the program against a modified version of it. |
| **GPLv3**[^14]       | Requires all modifications and derivatives to be licensed under the GPL when they are distributed; internal use is unaffected. Encourages, but does not guarantee, community contributions. |
| **AGPLv3**[^15]      | Like GPLv3 but extends the source-sharing obligation to users who interact with the software remotely over a network (e.g. if someone hosts your software as a service) (e.g. if someone hosts your software as a service). This makes AGPLv3 the usual choice where dual licensing is envisaged, because commercial users generally prefer to buy an exception rather than open their own code. |
| **EUPL**[^16]        | EU-focused license: compliant with European laws and available in all EU languages.                  |

For educators, the choice depends on your priorities: permissive licenses (e.g. MIT, Apache) maximize adoption, weak copyleft (e.g. MPL, LGPL) balances openness with integration, and strong copyleft (e.g. GPL) ensures derivatives to your EdTech remain open. Many open-source licenses are available; the licenses listed above are among the most widely used. More in-depth information on open source licenses can be found through the links in [Resources](#resources).

Whichever license you choose, use the official license text verbatim and unmodified, identify it by its SPDX identifier (for example Apache-2.0 or EUPL-1.2) as well as by name, and never independently draft your own ‘open source’ license.


<br>


## Decision-support tool for open-sourcing EdTech at TU/e

To aid the process of finding the correct license for your EdTech software, a decision support tool was developed. The tool serves as a starting point and helps you ask yourself the right questions and should be used together with the information in this document.

![Open Source License decision support tool](Square%20TNR.jpg)
*Figure 1 - Open Source License decision support tool*

> \*As previously mentioned, commercialization of open-source software is not impossible. One would then commercialize the service of the software rather than the software itself. If you wish to open-source your project in this way, we recommend contacting the KTO.\*

> \*\*Writing a software management plan can give you more insight into your time and funding for software management. See the next chapter for more information.\*\*

> \*\*\*Open sourcing a ‘dump’ repository lets you share your work with minimal future obligations. We recommend a permissive license (BSD-3-Clause, MIT or Apache 2.0) for maximum reuse whilst providing ‘as-is’ protection.\*\*\*


<br>


## Managing and sustaining open source software

After software has been released as open source, ongoing maintenance becomes essential to keep it usable, secure, and technically compatible with changing systems and dependencies. Without continued updates, changes in browsers, operating systems, or external libraries may eventually cause the software to become outdated or unusable.

In addition, publishing software as open source may create expectations from users regarding updates, support, issue resolution, and transparency about future development plans. The extent to which these expectations can realistically be met depends on the available time, resources, and governance structure behind the project.

This chapter explains what is needed to keep open-source software usable over time. It discusses the practical work involved in maintenance, the expectations that may arise after publication, and the governance structures that can help organize responsibilities when a software solution grows beyond its original team.

### Maintaining an open source project

Releasing educational software as open source typically does not end the development process; it marks the beginning of a different type of project management. Open-source projects require ongoing maintenance activities to ensure that the software remains functional, secure, and compatible with changing dependencies and technical environments. The amount of maintenance required depends strongly on the scope of the project and the level of openness chosen by the developers. Some maintenance activities are essential, such as updating dependencies or fixing critical issues, while other activities (such as reviewing external contributions or providing extensive user support) are optional but may significantly increase the workload.

Additionally, a developer may receive contributions. If a developer is open to contributions by the public, they must then review the contributions and decide on whether and how to merge them. Users may also raise issues that could be resolved[^17]. The most important choice to be made here is to determine which of these tasks you as a developer will or will not fulfil and how frequently this will be done. Most Git-platforms (e.g. GitHub, Gitlab) allow you to ‘archive’ repositories – indicating that there will be no further updates around this software, ending the development process.

Clear software management planning is therefore essential for sustainable open-source software. Such a plan should include a description of the software’s goals, whether users should expect frequent updates, whether the developer is open to outside contributions, guidelines for contributing, and the criteria used to evaluate proposed changes. Such transparency helps potential users and contributors understand what to expect and how they can participate and reduces the administrative workload for maintainers.

### Leadership and governance in open source projects

As open-source projects grow and attract more users and contributors, governance structures become increasingly important. Governance refers to the processes and roles that determine how decisions are made within a project and who is responsible for maintaining different aspects of the software[^18].

Depending on the size and scope of an open-source project, a governance structure may be more or less complex. For many smaller open source projects, a “benevolent dictator for life” model is used. This implies that the original creator alone decides on all major choices to be made within the maintenance of the project. This may increase the workload for the creator, as they will have to check all contributions. However, for smaller projects this may even decrease the workload as it removes the need for implementing and discussing within a governance structure.

Many larger open-source projects (typically with 10+ involved developers) distinguish between roles such as contributors, maintainers, and a council. Contributors may participate by submitting code, reporting issues, or improving documentation, while maintainers typically guide the overall direction of the project and review contributions. The council then decides on larger decisions such as major directions for the project. Clearly defined roles help establish responsibility and make it easier for contributors to understand how they can participate and progress within the project community.

In academic contexts, governance structures are often connected to collaborations between multiple institutions, departments, or research groups. In such cases, governance may become part of a broader consortium structure in which responsibilities for maintenance, funding, and long-term development are shared across participating organizations.

Within the context of EdTech at TU/e, it is important to define clear roles and responsibilities for cross-departmental or external collaborations to ensure a fair distribution of workload. If your project is significant for your education and requires substantial time, consult your manager or head of department to arrange dedicated time. This ensures the project’s long-term sustainability whilst also making sure your efforts are recognized and properly valued.

Record what happens if the lead developer leaves TU/e, goes on long-term leave or changes role. Repository ownership and administrator rights should sit with the TU/e organisation account rather than an individual’s personal account.

Ultimately, effective governance helps ensure that open-source software remains maintainable and sustainable as your project evolves over time.

<br>


## How to open source your EdTech at TU/e

This chapter is for educators who have already concluded that open source is the right route for their software. Earlier chapters explained when open source may or may not fit, which license families exist, and what license compatibility means. This chapter translates those considerations into the practical preparation steps needed before publication. To illustrate this process, the figure below presents a simplified roadmap consisting of five stages: development, internal use, open-source decision, public release, and maintenance.

Although all stages are relevant, this guide primarily focuses on the latter three stages, as these are most critical when deciding whether and how to open source educational technology. At this point, educators must make strategic choices that will influence the future use, distribution, and sustainability of their EdTech. Note that whilst it is better to decide on a license *before* you start development, in practice this is often a decision which gets made during or after development.

### Self-check: can you open source your software on your own?

Most projects do not need to go through an extensive process at KTO. Instead, this route works on a trust basis: as an educator, you can perform the check yourself to determine whether your software can be open sourced. Because software owned by TU/e cannot validly be licensed by an individual staff member on the university's behalf, permission must come from the university. For this standard route, KTO has given that permission in advance for projects that meet every condition below. You are free to publish your EdTech as open source, without separate project-specific permission from KTO, if and only if you can confirm with absolute certainty that your software meets every one of these conditions.

Before you publish, confirm that all of the following conditions are met, and note down how you verified each one so that your check can be traced afterwards.

- **a) No commercialization or spin-off route is being considered.** There is no current or reasonably foreseeable intention to commercialize the software, transfer or license it to a startup, establish a spin-off, or preserve exclusivity for another party.
- **b) The project was funded entirely by TU/e.** No external funding, co-financing, grant, subsidy, consortium, sponsorship or collaboration agreement imposes conditions on ownership, publication, confidentiality, exploitation or licensing.
- **c) TU/e clearly controls all rights required for publication.** All code was created by TU/e employees as part of their assigned work, or TU/e has obtained written assignments or sufficiently broad licenses from every student, intern, guest researcher, contractor, company or other contributor.
- **d) No rights or strategic interests require individual KTO assessment.** There is no potentially patentable invention, registered design, confidential know-how, planned exclusive license, existing third-party claim or other reason to preserve exclusivity before publication.
- **e) All third-party software and materials may be published.** Dependencies, copied code, images, icons, fonts, audio, video, 3D models, datasets, teaching materials and other content have been identified. Their licenses and permissions are compatible with the proposed release, and all applicable notices and conditions have been met.
- **f) The repository is legally and technically ready for publication.** The repository and its history contain no personal data, student data, credentials, security secrets, restricted information, or material raising export-control, dual-use or sanctions concerns.

### Preparing your release

Whether you publish under the trust-based route or with support from the KTO, work through the following steps before you publish. Steps 1 to 4 show you how to verify the checklist conditions above; steps 5 to 10 prepare the release itself. The stages of the roadmap indicate when each step belongs in the broader lifecycle of your EdTech.

1. **Verify ownership and intellectual property rights**

   Confirm that TU/e has the legal right to publish the software as open source. Ensure there are no third-party agreements or restrictions that block publication, such as grant agreements, consortium agreements, student, intern or contractor arrangements, and the licenses of third-party components. Also, confirm if there is any patent, a registered design, or a spin-off built on this software (publishing source code is a public disclosure that destroys the novelty of any invention embodied in it that has not yet been filed). Obtain written confirmation from KTO before publication; an individual staff member cannot validly grant a license over TU/e-owned software on the university’s behalf, so this is not a decision the project team can take alone. Contact KTO IP experts at IP-kto@tue.nl.

2. **Review software dependencies**

   Check the licenses of all external components used in the software repository. Given that software frequently depends on numerous external libraries, it is essential to verify that all associated licenses are compatible with the chosen open-source license (refer to copyleft). This is also known as a Software Bill of Materials (SBOM)[^19]. This can be done manually, by keeping track of libraries used, or automatically using SBOM tools.

3. **Check that you may also publish non-code materials in the repository**

   EdTech may also bundle non-code material such as images, icons, fonts, audio, 3D models, question banks, course content, datasets, and increasingly AI-generated assets. Software licenses fit these poorly and an SBOM will not cover them. License them separately where you can (CC BY 4.0 is a common choice for documentation and content) and remove anything you do not hold the rights to.

4. **Remove personal data and credentials**

   EdTech repositories may contain student data in test fixtures, screenshots showing names, exported grades, API keys, tokens and internal URLs. Any personal data must be handled in line with the GDPR and TU/e’s privacy rules.

5. **Select an appropriate open-source license**

   Choose a license that aligns with your goals and the intended level of reuse. This decision is closely linked to the open-source decision stage in the roadmap and determines how others can use, modify, and distribute the software. Our KTO’s IP expert can assist you in making this decision.

6. **Prepare documentation**

   Provide clear documentation describing the purpose of the software, installation instructions, and contribution guidelines. Well-structured documentation is essential to support external users and contributors after the software is publicly released. The level of documentation can determine on the platform and type of software. See [Software Artefacts Checklist by Géant](https://wiki.geant.org/spaces/GSD/pages/1032978728/Software+Artefacts+Checklist) for more information.

7. **Plan and establish maintenance and governance structures**

   Define responsibilities for reviewing contributions, managing updates, and maintaining software over time. This step corresponds to the maintenance phase and is essential for ensuring the long-term sustainability of the developed software.

8. **Decide how incoming contributions will be licensed**

   If you may ever want to relicense or dual-license the software, you must control the rights in every contribution. For example, through a Contributor License Agreement assigning or licensing rights to TU/e. Without one of these, a later license change requires the agreement of every contributor and is in practice impossible.

9. **Prepare software repository**

   Prepare your software repository for publishing by including the license file (and if required a notice) and additional information such as a readme, required libraries, and include information on maintenance frequency and duration.

10. **Publish the software repository**

   Host your repository on [TU/e’s EdTech GitHub](https://github.com/TUe-EdTech) so that others can access and contribute to the project. This marks the transition from internal use to public release. Publish only under an account linked to the TU/e organisation account, never from an unlinked personal account, on an official TU/e GitHub organization and confirm the repository contains a LICENSE file before you make it public: code published on GitHub without a license is not open source. Under GitHub’s terms other users may only view and fork it, and every other right remains reserved.

Once the software has been published, maintenance activities should follow the previously established maintenance and governance plan to ensure long-term usability and sustainability.

These steps help ensure that open-source software remains sustainable, legally compliant, and usable for other organizations and contributors.[^20] By aligning these practical steps with the stages in the roadmap, educators can better understand not only *what* actions are required, but also *when* they should be taken within the broader lifecycle of their EdTech.

In this way, the transition from internally developed educational software to publicly available open-source software becomes a more structured and manageable process.


<br>


## FAQ

### Does open source mean ‘free of charge’?

One of the main advantages of open source software is that it is often free to use. However, this is a result of its licensing terms rather than a defining characteristic. Because open source licenses allow anyone to use, modify, and share the software for nearly any purpose, most open source software is free. However, being free of charge is not part of the official definition of open source.

There are ways to monetize open source software indirectly, such as through dual licensing (e.g. free for education, paid for business) or open core (an open source core with paid proprietary extensions).[^21] Furthermore, some projects ask for voluntary contributions or financial support from organizations that use their software. This works with varying levels of success, and often with more success for developing new projects over maintenance[^22].

### Can an open‑source license be changed later?

Two things to consider in this regard. First, the license you granted on a version that has already been published cannot be revoked: anyone who received that version keeps their rights under it permanently. Second, whether you can change the license going forward depends on who owns the rights. If TU/e owns or controls all rights in the codebase, TU/e can release future versions under a different license and can license the same code commercially in parallel (dual licensing). What blocks a license change in practice is external contributions: each contributor holds copyright in their own contribution, and relicensing then needs the agreement of every one of them. Therefore, it's best to choose an appropriate license at the start, especially for collaborative projects.

### Who owns the copyright of open‑source EdTech developed at TU/e?

In most cases, educational software developed as part of employment at TU/e is owned by TU/e as the employer. Open sourcing the software does not change this ownership; instead, TU/e grants permissions to others through the selected open-source license. In projects with external partners, students, or multiple institutions, ownership and licensing rights may be more complex and should be clarified before releasing the software as open source.

Copyright in software written by a student, intern, guest researcher or external contractor does not automatically vest in TU/e and generally requires a written assignment (a deed or agreement under Dutch law). An exception may apply where a student is employed by TU/e, for example as a student assistant through EuFlex; in that case, the same copyright rules may apply as for other TU/e employees. If you are unsure about ownership or copyright, consult your department’s or KTO’s intellectual property (IP) experts or legal team.

### Is open source compatible with future commercialization or spin‑off creation?

Yes. Open sourcing EdTech does not automatically exclude future commercialization or the creation of a spin-off. If TU/e owns or otherwise controls all relevant intellectual property rights, it may release the software under an open-source license while also granting a startup or another commercial party a separate license through the KTO. This separate license can allow the company to use, modify and commercialize the software under terms that are independent of the open-source license. TU/e can also still transfer its intellectual property rights to the company, subject to the applicable legal and KTO procedures.

This possibility is not limited to a particular type of open-source license. However, the commercial relevance of a separate license depends on the license chosen for the open-source version. If the software is released under a permissive license, such as MIT or Apache-2.0, competitors may already have broad rights to use, modify and commercialize it. A separate commercial license may then provide limited additional value unless it also includes other rights or benefits, such as warranties, support, access to future versions, trademarks, documentation, know-how or proprietary components. With a copyleft license, such as GPL or AGPL, a separate license may be more valuable because it can allow the startup to use the software without some of the open-source license’s reciprocal obligations.

Open sourcing may nevertheless affect the commercial position of a future startup. Once the software has been released as open source, competitors can access, use and adapt it in accordance with the applicable license. Depending on that license, they may also be able to redistribute or commercially exploit the software. Even where redistribution is subject to copyleft or source-code obligations, competitors may still learn from the code, use it internally, provide competing services or develop an alternative offering. Open sourcing can therefore reduce the technological exclusivity or first-mover advantage available to a future startup.

Commercialization and open sourcing should not automatically be treated as alternative pathways, but the timing and license choice require careful consideration. If commercialization or spin-off creation is a realistic possibility, involve the KTO before releasing the software. The ownership of the code, rights in third-party components and contributions, the proposed open-source license, the competitive position and the prospective startup’s business model should be considered together. DRIVE can help project teams initiate this process as part of Route 3 - Scaling.

<br>


## Resources

Some resources to continue reading on open source related topics:

*Table 4 – Resources*

| **Resource** | **Description** |
| --- | --- |
| **License selection & Legal** | |
| [Open Source Initiative: approved licenses](https://opensource.org/licenses) | Official overview of approved open-source licenses; useful for checking whether a license is formally recognized as open source. |
| [TLDRLegal](https://www.tldrlegal.com/) | Plain-language summaries of common software licenses; helpful for orientation but always verify decisions against the full license text. |
| [Ministry of Health, Welfare and Sport: in-depth license analysis](https://minvws.opensourcewerken.nl/open-source-licenses-an-in-depth-analysis.pdf) | Detailed comparison of open-source licenses from a Dutch public-sector perspective; useful when legal or policy implications need closer review. |
| [Choose a License](https://choosealicense.com/) | Concise license-selection aid for common open-source licenses; useful for an initial choice before consulting TU/e support. |
| [Licentiewijzer](https://licentiewijzer.org/) | Dutch license-selection tool for comparing common licensing options in an accessible way. |
| [Interoperable Europe Licensing Assistant](https://interoperable-europe.ec.europa.eu/collection/eupl/licensing-assistant) | European tool for comparing license conditions and exploring how different open-source licenses relate to each other. |
| [Interoperable Europe Compatibility Checker](https://interoperable-europe.ec.europa.eu/collection/eupl/solution/licensing-assistant/compatibility-checker) | First screening tool for checking whether licenses can be combined; use it before making final license decisions. |
| [GÉANT: Software License Selection and Management](https://wiki.geant.org/spaces/GSD/pages/1032978710/Software+Licence+Selection+and+Management+in+G%C3%89ANT) | Research-and-education guidance on selecting, managing and documenting software licenses across projects. |
| **Technical Resources** | |
| [Open Source Guides](https://opensource.guide/) | Practical guidance on starting, maintaining and growing open-source projects; useful for repository setup and community expectations. |
| [SBOM tools](https://openssf.org/technical-initiatives/sbom-tools/) | Overview of tools for generating a Software Bill of Materials, helping you identify dependencies and their licenses. |
| [ScanCode Toolkit](https://scancode-toolkit.readthedocs.io/en/stable/) | Tool for scanning source code to identify licenses, copyrights and dependencies before publication. |
| **Documentation & Governance** | |
| [GÉANT Software Artefacts Checklist](https://wiki.geant.org/spaces/GSD/pages/1032978728/Software+Artefacts+Checklist) | Checklist for the documentation and project artefacts expected around reusable software, such as README, license and contribution files. |
| [Make a README](https://www.makeareadme.com/) | Practical template and guidance for writing a clear README that helps others install, use and contribute to the software. |
| [Opensourcewerken.nl: introduction and frequently asked questions](https://opensourcewerken.nl/page/view/4dac37ab-3e3c-4f9c-8cd4-a7b9beafc16c/veelgestelde-vragen) | Accessible Dutch public-sector introduction to open source, including common questions on reuse, licensing and governance. |
| [Open Source Guides: best practices for maintainers](https://opensource.guide/best-practices/) | Practical guidance on maintaining an open-source project, including communication, contribution handling and long-term stewardship. |
| **TU/e-specific Resources** | |
| [TU/e Policy on Intellectual Property created by TU/e Staff Members](https://assets.w3.tue.nl/w/fileadmin/KTO/20251023%20TUe%20Policy%20on%20Intellectual%20Property%20created%20by%20TUe%20Staff%20Members.pdf) | Use this policy to check ownership and IP considerations before publication; combine it with KTO advice for project-specific decisions. |
| [KTO IP experts](https://www.tue.nl/en/impact/intellectual-property-rights/intellectual-property-rights-for-staff) | Contact point for questions about intellectual property, ownership, licensing and possible valorisation routes for TU/e software. |
| [TU/e EdTech GitHub](https://github.com/TUe-EdTech) | Recommended public location for publishing TU/e EdTech repositories when the project is ready for broader reuse and collaboration. |
| [TU/e GitLab](https://gitlab.tue.nl/) | Internal TU/e repository option for development, collaboration or restricted sharing before a project is made publicly available. |
| [DRIVE program](https://drive.tue.nl/) | TU/e program for innovation in education through technology. |

<br>


## Glossary

| **Term**                                | **Definition**                                                                                                                                                                            |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Committers**                          | Contributors who have permission to directly apply changes to the project’s codebase.                                                                                                     |
| **Contributors**                        | Individuals who participate in a project by submitting code, reporting issues, or improving documentation.                                                                                |
| **Copyleft**                            | A legal approach that uses copyright to ensure open-source software remains open. Strong copyleft requires all modified versions to stay open source. Weak copyleft only requires changes to the original code to stay open. Permissive licenses allow use in proprietary software. |
| **Dependency**                          | An external software component or library that a project relies on to function.                                                                                                           |
| **Derivative works**                    | Software that is based on or incorporates existing software and may be subject to the original license conditions.                                                                        |
| **Digital autonomy**                    | The ability of an organization or public institution to maintain control over its digital infrastructure and technologies.                                                                |
| **Governance**                          | The structures and processes through which decisions are made, and responsibilities are assigned within a project.                                                                         |
| **Intellectual property (IP)**          | Legal rights that protect creations such as software, including copyright and patents.                                                                                                    |
| **License**                             | A legal document defining how others can use, modify, and share your software. The choice of license is a key strategic decision when open-sourcing EdTech.                                |
| **License compatibility**               | The extent to which different software licenses can be combined without creating legal conflicts or restrictions.                                                                         |
| **Maintainers**                         | Individuals responsible for managing and updating an open-source project, including reviewing contributions and guiding development.                                                      |
| **Permissive licenses**                 | Open-source licenses that allow software to be freely used, modified, and redistributed with minimal restrictions, including use in proprietary software.                                 |
| **Proprietary software**                | Software whose source code is not publicly available, and whose use, modification, and redistribution are restricted by the owner or copyright holder; often distributed as paid software |
| **Software-as-a-Service (SaaS)**        | A model in which software is provided online as a service, without users accessing the underlying source code.                                                                            |
| **Source-available**                    | Software whose source code is visible but not freely reusable or redistributable under open-source terms.                                                                                 |
| **Strong copyleft licenses**            | Licenses that require any derivative work to be distributed under the same open-source license.                                                                                           |
| **Weak copyleft licenses**              | Licenses that require modifications to the original open-source components to remain open, while allowing the software to be combined with proprietary elements.                          |


---

## References

[^1]: [https://www.fsf.org](https://www.fsf.org) - The Free Software Definition  
[^2]: [https://opensource.org/osd](https://opensource.org/osd) - Open Source Initiative definition.  
[^3]: [https://opensourcewerken.nl/](https://opensourcewerken.nl/) - Open source werken in de publieke sector (richtlijnen en stappen)  
[^4]: [https://interoperable-europe.ec.europa.eu/](https://interoperable-europe.ec.europa.eu/) - Interoperable Europe Act  
[^5]: [https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/16213-European-Open-Digital-Ecosystems_en](https://ec.europa.eu/info/law/better-regulation/have-your-say/initiatives/16213-European-Open-Digital-Ecosystems_en) - European Open Digital Ecosystems  
[^6]: [https://www.rijksoverheid.nl/onderwerpen/digitale-overheid/open-overheid](https://www.rijksoverheid.nl/onderwerpen/digitale-overheid/open-overheid) - Open Overheid  
[^7]: [https://opensource.guide/building-community/](https://opensource.guide/building-community/) - Building Welcoming (Open Source) Communities  
[^8]: [https://sourceavailable.org/](https://sourceavailable.org/) - Source Available Licenses  
[^9]: [https://mit-license.org/](https://mit-license.org/)  
[^10]: [https://opensource.org/license/BSD-3-clause](https://opensource.org/license/BSD-3-clause)  
[^11]: [https://www.apache.org/licenses/LICENSE-2.0.html](https://www.apache.org/licenses/LICENSE-2.0.html)  
[^12]: [https://www.mozilla.org/en-US/MPL/2.0/](https://www.mozilla.org/en-US/MPL/2.0/)  
[^13]: [https://www.gnu.org/licenses/lgpl-3.0.en.html](https://www.gnu.org/licenses/lgpl-3.0.en.html)  
[^14]: [https://www.gnu.org/licenses/gpl-3.0.en.html](https://www.gnu.org/licenses/gpl-3.0.en.html)  
[^15]: [https://www.gnu.org/licenses/agpl-3.0.en.html](https://www.gnu.org/licenses/agpl-3.0.en.html)  
[^16]: [https://eupl.eu/](https://eupl.eu/)  
[^17]: [https://opensource.guide/best-practices/](https://opensource.guide/best-practices/) - Best practices for maintainers  
[^18]: [https://opensource.guide/leadership-and-governance/](https://opensource.guide/leadership-and-governance/) - Leadership and Governance in Open Source  
[^19]: [https://github.com/resources/articles/what-is-an-sbom-software-bill-of-materials](https://github.com/resources/articles/what-is-an-sbom-software-bill-of-materials) - What is an SBOM (Software Bill of Materials)?  
[^20]: [https://opensourcewerken.nl/](https://opensourcewerken.nl/) - Open source werken in de publieke sector (richtlijnen en stappen)  
[^21]: Content based on github.com/github/opensource.guide used under the CC-BY-4.0 license.  
[^22]: [https://doi.org/10.7554/eLife.79897](https://doi.org/10.7554/eLife.79897) - Cycling on the Freeway: The perilous state of open-source neuroscience software – Westner (2025)

