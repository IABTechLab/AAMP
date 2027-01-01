# AAMP 3.0

**Agentic Advertising Management Protocols**, by IAB Tech Lab

AAMP is how AI agents buy and sell advertising. A buyer's agent and a seller's store use it to find each other, show who is asking, make a deal and look after it.

**[See how it works](https://iabtechlab.github.io/aamp-explorer/)** · **[Read the protocol](spec/aamp-3.0.md)** (working draft)

## The parts

| | What it does | Status |
| :--- | :--- | :--- |
| **[The AAMP protocol](spec/aamp-3.0.md)** | The calls between a buyer's agent and a seller's store | Working draft, for comment |
| **[Buyer Passport](https://github.com/IABTechLab/buyer-passport)** | Shows who a buyer is, and which client it buys for | Working draft |
| **[OpenProposal](https://github.com/IABTechLab/OpenProposal)** | The deal: what is offered, at what price, and what was agreed | 1.0 released |
| **[Proposal Store](https://github.com/IABTechLab/proposal-store)** | Open-source software a publisher can run to sell to any agent | Working draft |

The first three are rules. Proposal Store is one product that is being built to follow them.

## Use only what you need

You don't have to run Proposal Store. If you already have a product for selling or ordering media, it can follow the same rules and deal with the same agents.

| You are | Start here |
| :--- | :--- |
| A publisher | [Try a practice store](https://iabtechlab.github.io/aamp-explorer/#start-publisher) |
| An agency or a brand | [Keep your agent, add a passport](https://iabtechlab.github.io/aamp-explorer/#start-buyer) |
| A marketplace | [Offer publishers' proposals](https://iabtechlab.github.io/aamp-explorer/#start-marketplace) |
| A company with its own product | [Use your product, or add to our store](https://iabtechlab.github.io/aamp-explorer/#build) |

## What it builds on

AAMP agrees the deal. Existing standards deliver it, such as OpenDirect, the Deals API and OpenRTB. See [OpenProposal § 1.1](https://github.com/IABTechLab/OpenProposal/blob/main/spec/openproposal-3.0.md#11-downstream-standards).

## Versions and contributing

- Each repository has its own versions, published as GitHub tags with release notes.
- Comments on the protocol go in [this repository's issues](https://github.com/IABTechLab/AAMP/issues). Comments on a part go in that part's repository.
- Discuss a change that affects more than one part here first.
- Every repository follows the [contribution policy](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md).

## Disclaimer
THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE.
