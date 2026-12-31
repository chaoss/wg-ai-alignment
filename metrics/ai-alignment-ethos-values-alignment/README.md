# AI Alignment ETHOS Protocol Values Alignment

This metric model will eventually be a set of metrics which allow a community to determine how well a model, agent, skill or other component managed in a harness aligns with the expressed values of that community, as defined by the [ETHOS Protocol](https://ethos-protocol.ai/).

To that end, a **first** goal is to determine what governing bodies, list-keepers (think SBOM) and foundations are already collating lists of attributes associated with the [social, economic and ecological](https://ethos-protocol.ai/faq/#beyond-technical-enforcement-what-else-will-influence-compliance) considerations in ETHOS ([which are based on the UNESCO definition for ethical AI](https://ethos-protocol.ai/faq/#how-do-you-define-ai-ethics)).

This will allo us to build on what exists, and to discuss and plan for filling gaps we might need to.  For now, we are just colelcting sources, the proess of evaluating and rating will happen when we confirm the attributes the ETHOS Protocol requires.



## Existing Technology Metadata Resources and Stewards

| Maintainer / Steward | Metadata Resource | Applies To | Resource Type | Available or Supported Metadata | Limits |
| --- | --- | --- | --- | --- | --- |
| OpenCode / Models.dev community | [Models.dev](https://models.dev/api.json?type=all) | Models | Catalogue | Model identity, providers, pricing, open weights, capabilities, token limits | "Specialized model types are omitted by default." "The currently supported model type is `decision`." |
| OWASP Foundation | [CycloneDX ML-BOM](https://cyclonedx.org/docs/1.7/json/) | Models, datasets | Specification | Energy source, energy supplier, energy consumption, emissions, lifecycle activities, datasets, ethical risks | Not stated |
| Linux Foundation / SPDX community | [SPDX AI Profile](https://spdx.github.io/spdx-spec/v3.0.1/model/AI/Classes/AIPackage/) | Models, AI software | Specification | AI package information, energy consumption, training parameters, intended use | Not stated |
| Hugging Face | [Model Cards](https://huggingface.co/docs/hub/model-cards) | Models | Documentation format with structured metadata | Licensing, datasets, training location, hardware, emissions, intended use, ethical considerations | Not stated |
| Green Web Foundation | [Green Web Dataset](https://www.thegreenwebfoundation.org/tools/green-web-dataset/) | Hosting providers | Dataset | Verified green hosting providers, upstream infrastructure providers, environmental evidence, verification dates, IP addresses | "drawn from data submitted by the hosting organisations themselves"; snapshots contain "the last 12 months worth of green domains" |
| Green Web Foundation | [AI Model Sustainability Directory](https://carbontxt.org/ai-model-cards) | Models | Directory | Training emissions, training location, hardware, training type, emissions calculation source | "BETA"; "It is under development."; data from "AI model cards from Hugging Face that are listed with `co2_eq_emissions` metadata" |
| Green Web Foundation | [carbon.txt](https://carbontxt.org/) | Organizations | Specification | Organizational sustainability disclosures, supporting evidence, references to AI model cards | Not stated |
| Hugging Face and research partners | [AI Energy Score](https://huggingface.github.io/AIEnergyScore/) | Models | Benchmark and dataset | Inference energy consumption, model identity, task type, energy efficiency | "focusing on inference"; "10 common tasks"; "All benchmarks are conducted exclusively on NVIDIA H100 GPUs, and the score is focused solely on GPU energy" |
| Global Legal Entity Identifier Foundation (GLEIF) | [Global LEI Index](https://www.gleif.org/en/lei-data/gleif-api/) | Organizations | Registry | Legal entity identity, legal form, jurisdiction, registered address, organizational relationships | "information on a legal entity identifiable with an LEI" |
| ecosyste.ms | [Open Source Ecosystem Datasets](https://ecosyste.ms/api) | Open source projects, maintainers | Datasets / APIs | Maintainer identity, self-reported location, organizational affiliation, repository ownership, sponsors, sponsorship relationships, grants, donations, licensing, dependencies and project activity | "sponsors on GitHub Sponsors"; "grants, donations, and sponsorships from Open Collective" |
| Porkbun | [Agent Name Service (ANS)](https://porkbun.com/ans) | Agents | Registry | Agent name and version, description, capabilities, domain, identity certificate, DNS records, transparency log entry | "Experimental."; "don't rely on it for anything critical yet"; "on any domain registered at Porkbun"; "It says nothing about whether what the agent does is safe or useful." |
