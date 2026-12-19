---
layout: page
<!--type: cheat_sheet-->
title: About
search_exclude: false
contributors: [Lisbeth Jahren, Live Kvale, Jenny Ostrop]
page_id: support_02_about_research
description: Supporting DMP Information, Administrative information, Research project, Contributors, Funding
sidebar: dmp_supporting_information
dsw:
- name: About
  uuid: knowledge-models/d85c6b88-c504-4799-84ed-030c87d90001/preview?questionUuid=7ed9939b-b85c-48bf-87f5-2aa081bb5267
cessda:
- name: Planning
  url: https://dmeg.cessda.eu/Data-Management-Expert-Guide/1.-Plan
rdmkit:
- name: Planning
  url: https://rdmkit.elixir-europe.org/data_management_plan
---

{% include callout.html type="tip" content="
**Why is this topic important**

* Administrative information about the project will be of interest both for project members as well as parties external to the project.
* Contextual information about the research project puts the DMP in context and is thus useful information for anyone reading or evaluating the DMP. Be clear about contributions to the DMP and the data management in the project.
* Make notes about relevant related information.
" %}

<code> NB! For projects with particular information security requirements (e.g. dual use research, protection of intellectual property rights and commercial interests), already the DMP itself could be sensitive information. If applicable, clarify this with your IT department.</code>

## About this chapter

This chapter collects administrative information about the data management plan (DMP) itself and the research project for which the DMP is written. In this chapter you should provide context about the DMP, refer to relevant related information, describe project funding, and who contributes to data management in the research project. This is useful information when making data accessible, and where possible, the information is enriched with persistent identifiers.

### Seeing the DMP in context

Collecting information about the research project is important to understand the DMP and also allows to export this information in a structured way. In some cases, there will be several DMPs related to a project or a DMP should be seen in relationship to other formal documents.

### The research-performing institution(s)

The research institution has an overarching responsibility for following the applicable legislation and ensuring that research ethical norms are followed. In all research collaborations, it is important to define roles and responsibilities and document them in agreements or contracts.

Research institution commonly have policies or guidelines for data management, sometimes as part of Open Science guidelines. There may also be specific routines or processes to be followed. Identifying such policies, guidelines, or processes will help you recognize research data management requirements and routines to be aware of.

According to the [Act relating to the processing of personal data (The Personal Data Act, Norwegian: Personvernloven)](https://lovdata.no/dokument/NLE/lov/2018-06-15-38) the host institution usually is the data controller. If responsibility is to be shared between institution, this must be contractually specified.

In projects that are regulated by [the Health Research Act (Norwegian: Helseforskningsloven)](https://lovdata.no/dokument/NL/lov/2008-06-20-44), the host institution acts as [research-responsible entity (Norwegian: Forskningsansvarlig)](https://www.forskningsetikk.no/ressurser/fbib/lover-retningslinjer/forskningsansvarlig-ihht-helseforskningsloven/ "2024-07-17").

### External funding

Most research funders have [policies on research data management and require data management plans](/pages/support_00_dmp_requirements). Furthermore, certain funding schemes or calls can include requirements e.g. on the use of specific data infrastructure.


## Question-specific guidance

### This DMP is related to other DMP(s) or formal document(s)

If there are several data management plans within a project, this field is used to show relations. It is for example common to create separate DMPs for different work packages in complex projects. For research centres or research consortia, often the term 'umbrella DMP' is used to describe overarching principles and routines.

Also other formal documents with a relation to the DMP can be listed here, such as data collection plans for research cruises or expeditions, and Software Management Plans or other types of Output Management Plans.

### Contributor(s)

List all person contributing both to the DMP and the data management in the project.

Name is written Given-name Family-name; e.g. Niels Henrik Abel.

Institutional email addresses as contact email are preferred.

[ORCIDs](https://orcid.org/) are recommended to unambiguously identify researchers. If contributors do not have an ORCID they should create one – it's free of charge.

Affiliations are added at an institutional level and harvested from the [ROR registry of research organizations](https://ror.org/).

Roles should be added to specify their contribution (following the [DataCite contributor type](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/contributorType/ "2024-09-09") definitions). Examples of roles are:

* Contact Person
* DMP Contributor (involved in writing this DMP)
* Project Leader
* Supervisor
* Data Collector
* Data Curator
* Data Manager/ Data Steward
* Project Manager
* Project Member
* Work Package Leader
* Other (if none of the roles above fit, for contribution in more general terms)

### Involved institution(s)/partner(s)

Specifying the host institution and possible collaboration partners is important as this defines legal responsibilities and implies which guidelines are to be followed. The questionnaire is integrated with the [Research Organization Registry (ROR)](https://ror.org/search "2024-07-16") to unambiguously identify institutions. In case the organisation is not registered, type the name and click outside of the text box and the string will be saved.

Please identify both the host institution (In multi-partner projects: coordinating institution) and possible collaboration partners or external parties/subcontractors contributing to the project. If your project has scientific collaborators or external partners, please indicate any relevant contracts or collaboration agreements for later reference. If documents to not have an unique identifier, refer e.g. to the document number in the institutional archival system.\
Formalising collaboration in an agreement/contract is recommended. It can include who has access to and/or controls what data, assign responsibilities to project partners, and define under what license data and other projects results will be published.

We assume that the localization of the host institution (in multi-partner projects: coordinating institution) defines the applicable legislation. If this should not apply, make sure to indicate this as a relevant agreement related to the collaboration partner.

For help with contract-related questions contact legal advisors at your institution:

* [NTNU: Kontraksmaler og signeringsfullmakt *Norwegian only*](https://i.ntnu.no/wiki/-/wiki/Norsk/Kontraktsmaler+og+signeringsfullmakt "2024-09-04"){:lang="no"}
* [UiB: Contracts and legal counselling *Norwegian only*](https://www.uib.no/boa/17236/kontrakter-og-juridisk-r%C3%A5dgivning "2024-09-04"){:lang="no"}
* [UiO: Contracts](https://www.rutiner.uio.no/english/procedures-guidelines/research/contracts/ "2024-09-04")
* [UiT: Agreements for research](https://en.uit.no/om/internasjonalisering/portal?p_document_id=481109 "2024-09-04")

Further information:

* [The Research Council of Norway: Collaboration agreements](https://www.forskningsradet.no/en/financing/received-funding/collaboration-agreements/)

#### Which institutional policies and guidelines for research data management or Open Science apply?

Specifying relevant policies or guidelines will help you recognize research data management requirements and routines to be aware of. Research organisations commonly have policies or guidelines for data management, sometimes as part of Open Science guidelines (see the page on [RDM and DMP requirements](/pages/support_00_dmp_requirements#institutional-policies-and-guidelines)). If your research unit has defined own guidelines, these too should be consulted and referred to here.

To many projects, additional data management and DMP guidelines by research funders will be relevant. If applicable for your project, relevant guidelines can be specified together with project funding information in the chapter [About the research project](/pages/support_02_about_research).

Please use the 'Add' button for adding any new policy/ guideline. Selecting your institution will provide a link to recommended guidelines. You can also paste a guideline url in the search box, e.g. to add a policy/guideline specific to your research unit.

Institutional research data management policies:

* [NTNU Policy for Open Science](https://www.ntnu.edu/policy-for-open-science "2024-07-17")
* [UiB Policy for Open Science](https://www.uib.no/en/foremployees/142184/university-bergen-policy-open-science "2024-07-17")
* [UiO Policies and guidelines for research data management](https://www.uio.no/english/for-employees/support/research/research-data-management/policies-guidelines.html "2024-07-17")
* [UiT Principles and guidelines for management for research data](https://en.uit.no/research/research-dataportal/art?p_document_id=729171#mod_729184 "2024-07-17")

Further information:

* [RDM resources in Norway (RDMkit): Institutional policies on research data](https://rdmkit.elixir-europe.org/no_resources#institutional-policies-on-research-data)

### Starting date of the project / Ending date of the project

Enter the project's start and end dates. Be sure to update the information if there are any changes, such as an extended end date.

### Project description

Providing a project description puts the DMP in context and is thus useful information for anyone reading or evaluating the DMP.\
A project description/abstract can be provided in two ways: By linking to existing information in an external source, e.g. a project description or abstract in a funder database (be sure that the link is to information openly available). Alternatively you can manually enter a project description (in text box).

### Did you or do you plan to apply for external project funding?

You should list all funding that enables the project or that you applied for.

#### List project funding

Use the 'Add' button for adding new funding. For projects funded by the Research Council of Norway (RCN) or EU projects, you can import project information from their respective project databases.

##### Manual entry
If you cannot find the project and for other funders, enter the information manually. You will be able to select a funder from the ROR research funder registry. Examples of common funders as registered in ROR:
* The Research Council of Norway (id: [00epmv149](https://ror.org/00epmv149))
* Norwegian Regional Health Authorities
    * Southern and Eastern Norway Regional Health Authority (Helse Sør-Øst, id: [02qx2s478](https://ror.org/02qx2s478)))
    * Western Norway Regional Health Authority (Helse Vest, id: [001212e83](https://ror.org/001212e83))
    * Central Norway Regional Health Authority (Helse Midt, id: [04t838f48](https://ror.org/04t838f48))
    * Northern Norway Regional Health Authority (Helse Nord, id: [05f6c0c45](https://ror.org/05f6c0c45))
* Norwegian foundations
    * Norwegian Cancer Society (id: [01925vb10](https://ror.org/01925vb10))
    * Trond Mohn Foundation (id: [018zj6955](https://ror.org/018zj6955))
    * Kristian Gerhard Jebsen Foundation (ide: [021g6tq38](https://ror.org/021g6tq38))
    * Stiftelsen Dam (id: [02esmmc86](https://ror.org/02esmmc86))
* European Commission (id: [00k4n6c32](https://ror.org/00k4n6c32))
    * European Research Council (id: [0472cxd90](https://ror.org/0472cxd90))
    * European Innovation Council (id: [05cx8cy07](https://ror.org/05cx8cy07)

**Grant number and Link/reference to project in funder database**
It will be important to provide the unique identificator for the grant while reporting your project results. If applicable, add a link to the project in the funders project database.

* The Research Council of Norway usually assigns a 6-digit project number which is registered in [prosjektbanken](https://prosjektbanken.forskningsradet.no/)
* The Norwegian Health Regions assign grant numbers through [ihelse - forskningsprosjekter](https://forskningsprosjekter.ihelse.net/)
* EU projects are registered in the [CORDIS - EU research results](https://cordis.europa.eu/search) database
* [Dimensions](https://www.dimensions.ai) is a commerical service collecting data from research project databases and CRIS systems, providing it e.g. to ORCID

#### Which research data management requirements does the funder set?

Specifying relevant policies or guidelines will help you recognize research data management requirements and routines to be aware of. Research funders commonly have policies or guidelines for data management, sometimes as part of Open Science guidelines (see the page on [RDM and DMP requirements](/pages/support_00_dmp_requirements#funder-policies-and-guidelines)).

Please use the 'Add' button for adding any new policy/ guideline and specify the respective url.

Further information:

* [RDM resources in Norway (RDMkit): Funder policies on research data](https://rdmkit.elixir-europe.org/no_resources#funder-policies-on-research-data)