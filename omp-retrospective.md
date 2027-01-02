# From Ontological Methodology to Agentic Operational Infrastructure: A 2018 Vision Revisited

[**Nemr Hallak**](https://github.com/papotus)

2 January 2027 · Historical retrospective and architectural proposal

## Abstract

A Volentix Labs document dated February 2018 described an organization in which people and software could share structured knowledge, demonstrate competence, perform defined units of work and coordinate decisions through distributed protocols. The Ontological Methodology Proposal (OMP) brought these ideas together in the context of decentralized applications. This retrospective examines the original architecture, distinguishes its proposals from the subsequent engineering record, and develops a testable principle for today's intelligent systems: reliable collective work depends on how knowledge, authority and execution are organized, as much as it depends on the capabilities of individual agents.

## 1. The problem was larger than cryptocurrency

A capable AI agent can read an invoice. That does not give it the authority to pay it. Someone must establish which suppliers are approved, how much can be spent and who answers for a mistake.

Adding intelligence to an organization does not solve the problem of organizing it.

I encountered a version of this problem in 2017, during the early work that led to Volentix. We were trying to make complex digital assets intelligible to ordinary people and allow them to transact directly with one another. But our ambitions went further. If independent people and programs could work together without a conventional hierarchy, how would they share an understanding of a problem, establish their competence, divide the work and correct one another?

Perhaps the most important influence on my understanding of ontology was [Richard Howlett](https://www.w3.org/groups/cg/webpayments/former-participants/) of Espaces Semantiques. As I recall our conversations in 2017, Richard helped me see how structured knowledge could provide a foundation for the larger vision we had for Volentix. Those conversations changed my understanding of what could be built.

The OMP was an attempt to put that architecture into writing. The document carries a February 2018 version date. An editable file was created on 30 January 2018 and revised later that year; the text was circulating by June. My role was to develop the vision and requirements and connect the research and product disciplines. Its written development and technical realization were collective efforts.

Our tools then included semantic systems, blockchain protocols and decentralized governance. The problem remains recognizable today: intelligence at the level of individual agents does not, by itself, make an intelligent organization.

## 2. Knowledge must have structure

The OMP began with the premise that intelligent applications need a structured understanding of the domain in which they operate. It proposed using shared concepts, relationships and rules to help independent participants interpret the same information (OMP, pp. 8–9).

A corporate ontology defines what the important things in an organization mean, how they relate to one another and which rules apply. It is more than a collection of documents.

The OMP explicitly drew on existing approaches, including [OWL](https://www.w3.org/TR/owl2-overview/) and the [Financial Industry Business Ontology](https://spec.edmcouncil.org/fibo/). Enterprise ontologies had already been developed through research such as the University of Toronto's [TOVE project](https://eil.mie.utoronto.ca/projects/tove-project/), documented in 1992. The contribution of the OMP as a design proposal was to combine structured knowledge with an organizational protocol for decentralized work.

A modern implementation need not adopt the original blockchain stack to preserve this principle. Returning to the invoice example, the system needs to understand the relationships between the supplier, the purchase order, the amount and the applicable spending limit. It must know which evidence supports those facts, which actions are permitted and when a human must decide.

## 3. From agents to an organization

The OMP defined an agent as a person or a computer program capable of completing a work unit. It proposed role-specific competency tests before an agent could accept work and access to learning resources for participants who needed to qualify. Work was divided into small, pre-costed units, typically two to four hours, which qualified participants could select according to their availability and interests (OMP, pp. 12–14).

These components had important precedents. [Reid G. Smith's Contract Net Protocol](https://doi.org/10.1109/TC.1980.1675516), published in 1980, formalized coordinated task allocation among distributed problem solvers. The OMP itself acknowledged [Kunz and Rittel's issue-based information systems](https://www.escholarship.org/content/qt5cj786v8/qt5cj786v8.pdf) (1970), which provided the basis for the [dialogue-mapping method developed by Jeff Conklin](https://storage.ghost.io/c/72/d5/72d522ba-f2e5-4415-a19c-d8f567c36347/content/files/2022/06/Wicked-Problems---Social-Complexity.pdf) (2005). The [MOISE+ model](https://doi.org/10.1007/3-540-36127-8_12), presented in 2002, had already addressed the structure, functions and obligations of agents in an organization. Small tasks with qualification requirements also predated our work in crowdsourcing.

I do not claim priority over these fields. The question we were trying to answer was how shared semantic models, qualified human and software participants, reusable knowledge and economic incentives could operate within one decentralized organizational methodology.

Three questions are particularly important today:

- What does an agent know?
- What is it competent and authorized to do?
- How do we know whether the work it performed is correct?

A plausible answer is no guarantee that an agent is qualified to authorize a payment, approve a contractual commitment or change a production system. These are separate questions that an organization must answer explicitly.

A [2025 study of multi-agent language-model systems](https://arxiv.org/abs/2503.13657) classified observed failures into problems with system design, coordination between agents and verification of completed tasks. It is striking how much of the problem is organizational.

The OMP's first-come-first-served approach to assignments illustrates one limitation of our original design. Modern systems must account for priority, dependencies, capacity, authority, acceptance criteria and escalation. Flexibility without accountability is not sufficient.

## 4. Knowledge that can be reused and verified

The proposed Volentix Learning Registry was a distributed register of educational resources created within a network of linked libraries. Rather than maintain every publication as a separate, indivisible document, the OMP proposed reusable topics that could be updated and assembled into different publications (OMP, pp. 13–16).

The proposal explicitly referenced [DITA](https://docs.oasis-open.org/dita/v1.0/dita-v1.0-spec-os-ArchitecturalSpecification.pdf), an OASIS standard dating to 2005 for organizing reusable topics. Distributed educational-resource registries also had an earlier precedent: the [Learning Registry](https://www.sri.com/wp-content/uploads/2021/12/the_learning_registry_building_a_foundation_for_learning_resource_analytics.pdf) released in beta in 2011. The Volentix design applied such principles to a system of corporate and personal knowledge, linked to defined roles and incentives.

The OMP outlined roles for researchers, dialogue mappers, fact-checkers and authors. An April 2018 working document in the archive contains financial and technical concepts organized as questions and answers. It is a small example of work on structured knowledge, not proof that the complete distributed registry was operating.

Today, the value of modular knowledge is inseparable from its provenance. If twenty outputs depend on one piece of information, what happens when that information turns out to be wrong? A sound system must preserve the original source, identify its dependent outputs and record which decisions were made using which version. Existing standards such as the [W3C PROV Data Model](https://www.w3.org/TR/prov-dm/) (2013) provide a foundation for representing that history.

## 5. From proposal to engineering

The public record of Volentix shows significant research and software development, spanning several years. It is important to distinguish what was proposed, what was prototyped, what was released and what was independently demonstrated in operation.

- **Venue:** The [backend](https://github.com/volentixlabsinc/venue-server) and [frontend](https://github.com/volentixlabsinc/venue-client) document a community contribution and reward platform. Its bounty mechanisms resemble the OMP's work-unit and incentive ideas; the repositories do not establish implementation of the competence or ontology layers.
- **VDex, 2018:** An [early Clojure repository](https://github.com/volentixlabsinc/vdex-clojure) records an exchange design using microservices and Kafka. Its README identifies the microservices as placeholders for later functionality, rather than evidence of a working exchange.
- **Distributed contribution, 2019:** The [public translation repository](https://github.com/Volentix/papers), a [February 2019 task announcement](https://hive.blog/utopian-io/@helo/translation-task-request-translating-the-whitepapers-of-the-volentix-digital-assets-ecosystem-dae) targeting 35 languages, and a [July 2019 Filipino translation report](https://ecency.com/@toffer/volentix-papers-translating-1-212-words-in-filipino-7) document coordinated human work. They do not establish that every translation or reward was completed.
- **Wallet and infrastructure:** [Verto](https://github.com/Volentix/verto/releases) has versioned software releases. The [smart-contract repositories](https://github.com/Volentix/volentix_contracts) preserve engineering work, and [VDex Node](https://github.com/Volentix/vdexnode) documents a research test network.
- **Work proposals, 2020:** The [Volentix Work Proposal System](https://github.com/Volentix/volentixwork) adapted an open-source worker proposal contract for VTX. Its [MIT license](https://github.com/Volentix/volentixwork/blob/master/LICENSE) credits EOS Nation, copyright 2019. The repository defines actions for proposal drafts, deposits, voting and claims. Live adoption has not been established.

One additional example is an August 2018 [VDex white paper source](https://github.com/Volentix/documentation/blob/31cd5044ca692bc435e19e63ac9fa807048f3a02/VDexWhitePaper.tex). It proposed that eligible participants establish a common factual basis before voting on a token crowdsale. The [bibliography at the same commit](https://github.com/Volentix/documentation/blob/31cd5044ca692bc435e19e63ac9fa807048f3a02/bibl.bib) cites Sylvain Cormier's 2017 work on a machine-based societal model. This was a proposed decision mechanism, not evidence of its implementation.

### Vespucci and the research programme

Volentix Labs in Canada worked with Pythagoras Systems in Greece and Semantic Labs in Bulgaria, as documented in the [November 2018 partner overview](https://medium.com/@pythagoras.systemscrypto/volentix-an-overview-ba3a8e610602). One of our principal research directions was Vespucci, a system for analyzing digital assets.

The [December 2018 design announcement](https://volentixlabs.medium.com/volentix-introduces-vespucci-for-comprehensive-cryptocurrency-market-analysis-ae304eeced98) and the [Vespucci Whitepaper](https://github.com/Volentix/papers/blob/8b75d666cb97862ea8590811a6a106ff851df904/vespucci-whitepaper/en-US/README.md), preserved in a January 2019 public repository commit, describe data collection, analysis, shared storage and user interfaces, with proposed machine-learning methods for combining the results. The white paper credits my original vision documents (NH) and updates by Alexis Anastasiou (AA).

As I recall, working with Professor Yiannis Emiris and his team involved not only defining product requirements but also examining how expert human judgment could contribute to the analytical process. The August 2018 VDex source also thanks Emiris for his comments.

Research associated with Vespucci reached the academic literature. Work by Emmanouil Christoforou, Ioannis Z. Emiris and Apostolos Florakis was listed on the [MARBLE 2019 conference programme](https://www.marble2019.org/agenda). Their scholarly chapter, [Neural Networks for Cryptocurrency Evaluation and Price Fluctuation Forecasting](https://doi.org/10.1007/978-3-030-37110-4_10), appeared in the Springer proceedings in 2020. It examined neural-network methods using market, blockchain and software-development data, cites the Vespucci project site, and acknowledges Alexis Anastasiou of Pythagoras Systems and Jason Theodorakopoulos. The authors disclose European Union research support and Christoforou's employment connection to Pythagoras Systems.

This is the researchers' academic work, not mine. It establishes a genuine research connection, not that these experimental capabilities were all deployed as part of the Vespucci web application.

Our team developed and released software. I have not found evidence that we deployed the complete OMP architecture or its full linked-learning registry. That is the distinction the historical record demands.

## 6. What an architect must learn from incomplete results

Volentix was also a token project. I was one of several people who led it, and partner companies helped sponsor its initial development. Its VTX token was built on EOS, and the project's own [Qualified Sale FAQ](https://volentixlabs.medium.com/vtx-qualified-sale-frequently-asked-questions-a90db359dab2) records the formal sale beginning on 28 February 2019. I received VTX as a contributor and traded and staked it. I write as a participant with a financial interest in this history, not as an independent observer. I may still hold VTX, although I have not verified the balance in years. This paper does not propose a revival of the token or solicit investment.

In September 2018, I wrote a governance draft called CODUS to help our engineers derive smart-contract requirements from it. The feedback exposed a fundamental challenge: expressing a vision and specifying a system that engineers can build and test are different tasks. We needed precise authority rules, measurable acceptance criteria and a method for demonstrating that the resulting governance system worked.

Looking back, I would have approached the architecture differently. We pursued too many interconnected objectives at once. The better approach would have been to prove individual capabilities, each supported by a defined budget, a clear user need and measurable outcomes, before attempting to combine them into an ecosystem.

The lesson is not to abandon ambitious architecture. It is to demand evidence at every stage of its realization. An architecture deserves to grow when the capability it promises has been demonstrated.

## 7. Agentic operational infrastructure

I use the term agentic operational infrastructure to describe the organizational layer that connects human and software participants to the knowledge, authority, tasks and evidence they need to accomplish reliable work.

The idea I would carry forward from the OMP is that this layer should make five things explicit:

1. A shared semantic model of the operating domain.
2. Defined capabilities, permissions and human responsibilities.
3. Modular tasks with dependencies, measurable acceptance criteria and accountable owners.
4. Traceable knowledge, evidence and decisions.
5. A mechanism for reviewing failures, correcting mistakes and revoking authority when necessary.

This is a hypothesis, and it can fail. I propose a small, reproducible invoice-approval experiment. Give two groups of agents the same model, tools, budget, business policies and evidence. One receives the policies in ordinary prose; the other receives the same facts organized into explicit roles, permissions, acceptance criteria and provenance records. A third group uses the structured representation without formal authority rules.

The initial test design would contain 60 synthetic invoice cases, including 20 valid cases and 40 with known faults: an unapproved supplier, an absent or mismatched purchase order, a spending-limit violation or falsified supporting evidence. Each group must approve, reject or escalate each case. Measure invalid approvals first, then unnecessary escalation, cost, completion time and the ability to correct an error.

A proposed success criterion is that the structured system makes no more than half as many invalid approvals as the prose baseline, without increasing unnecessary escalations by more than ten percentage points. A pilot should establish the feasibility of the protocol before the main test, with thresholds fixed in advance. The cases, prompts, scoring method and results, including failures, should be made available for independent reproduction. No results are claimed here; the benchmark remains to be built.

The technologies will change. The architectural challenge remains: to connect what participants know, what they are authorized to do and what they can demonstrate they have accomplished.

## Acknowledgments

I am grateful to Richard Howlett, whose generosity with ideas shaped how I think about knowledge.

[Dane Keller Rutledge](https://medium.com/@thegreatdane656) contributed to Volentix's legal and organizational thinking and wrote essays on [digital-asset ecosystems](https://medium.com/@thegreatdane656/fundamental-human-constituents-of-a-comprehensive-digital-assets-ecosystem-dae-fec9ef775f38) and [human-machine cooperation](https://medium.com/@thegreatdane656/an-integrated-community-of-humans-and-machines-must-work-together-to-ensure-a-sustainable-future-57e640825a4d). Our editorial collaboration included [Sovereign Identity and The Wallet of Wallets](https://www.waivio.com/@volentix/sovereign-identity-and-the-wallet-of-wallets), published in June 2019 under his byline and copyright.

Rhys Parry helped coordinate operations and the rollout of Verto and Venue. [Sylvain Cormier](https://medium.com/@pythagoras.systemscrypto/ezeos-getting-started-with-eos-16c618473425) contributed to blockchain research and development, including [EZEOS](https://github.com/Volentix/ezeos). [Gregory Luneau](https://github.com/gluneau) contributed to community architecture, the paper-translation repository and [Verto development](https://github.com/Volentix/verto/pull/45). [Berthony Samuel](https://ca.linkedin.com/company/volentix-labs) contributed to later Verto development, including [exchange integration](https://github.com/Volentix/verto/pull/384) and [bridge connectivity](https://github.com/Volentix/verto/pull/386). The [early Tauri project](https://github.com/tauri-apps/tauri/blob/tauri-api-v0.7.0/README.md) credits Parry and Luneau for their support.

I also acknowledge Alexis Anastasiou, Yiannis Emiris, the Vespucci researchers, EOS Nation and the wider community of engineers, translators and contributors. These credits concern the wider project. I have not established a complete list of contributors to the original OMP.

## References and source note

The historical document is Volentix Labs Inc., *Ontological Methodology Proposal & The Volentix Decentralized Management Protocol*, V1.1, dated February 2018, particularly printed pages 8–16. The cited archival copy is the 33-page text-cover PDF (988,228 bytes; SHA-256: `7ad454f04d190bdc1261b6bcb89e0727be173739c00d495122ba2f236bfc1721`). The original is held privately; this paper does not reproduce it or assert ownership of its copyright. The original's page references follow its printed contents.

The public August 2018 VDex LaTeX file is identified by [commit 31cd5044](https://github.com/Volentix/documentation/commit/31cd5044ca692bc435e19e63ac9fa807048f3a02), dated 2 August 2018. The source's title identifies v0.1.0; the separate archival PDF examined bears v0.1.1 and 3 August 2018. The public source and its bibliography are linked in Section 5 instead of the now-unavailable former PDF hosting address.

Additional primary sources and publications are linked at the relevant claims throughout the article.
