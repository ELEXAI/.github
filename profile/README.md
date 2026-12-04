<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elexis-eu/.github/main/profile/images/elexai-logo-neg.png">
  <img src="https://raw.githubusercontent.com/elexis-eu/.github/main/profile/images/elexai-logo-pos.png" alt="ELEXAI logo" width="420">
</picture>

# ELEXIS and ELEXAI – European Lexicographic Infrastructure

This organization holds the open-source code of the European Lexicographic
Infrastructure: the tools built in [ELEXIS](https://cordis.europa.eu/project/id/731015)
(2018–2022) and in its successor, ELEXAI (2026–2029).

**ELEXAI** (European Lexicographic Infrastructure for Artificial Intelligence) is a
Horizon Europe project (June 2026 – May 2029) that rebuilds the infrastructure
around large language models. It works in both directions: it uses high-quality
dictionary data to make LLMs better at understanding words and their meanings,
and it uses LLMs to make dictionaries easier to convert, link and edit.

🌐 [elex.is](https://elex.is/) · 📄 [ELEXAI on CORDIS](https://cordis.europa.eu/project/id/101293013) · 📄 [ELEXIS on CORDIS](https://cordis.europa.eu/project/id/731015)

## What ELEXAI is building

One set of services that work together and share sign-in and a common
dictionary graph:

| Component | What it does | Status |
| --- | --- | --- |
| **Dictionary conversion** ([Elexifier](https://github.com/elexis-eu/elexifier)) | Converts legacy XML and PDF dictionaries to [DMLex](https://docs.oasis-open.org/lexidma/dmlex/v1.0/dmlex-v1.0.html) XML, JSON and RDF, later through a chat interface | Being extended from ELEXIS |
| **Linking** ([LinkingTK](https://github.com/elexis-eu/linkingtk), [NAISC](https://github.com/insight-centre/naisc)) | Aligns senses and entries across dictionaries and languages, links entities, disambiguates word senses | In development |
| **Central dictionary graph** ([kg.elex.is](https://kg.elex.is/), [code](https://github.com/gremid/kg.elex.is)) | A multilingual Wikibase of DMLex-compatible dictionary data, mapped to Wikidata and OntoLex-Lemon | In development |
| **Dictionary editing** ([Lexonomy](https://github.com/elexis-eu/lexonomy), [lexonomy.elex.is](https://lexonomy.elex.is/)) | DMLex support and LLM-assisted features in the Lexonomy editor | In development |
| **Single entry point** | One portal to all services and the dictionary graph, with single sign-on | In development |

## Repositories

**ELEXAI**

| Repository | Description |
| --- | --- |
| [linkingtk](https://github.com/elexis-eu/linkingtk) | Toolkit for entity alignment, entity linking, word sense disambiguation and word sense alignment, with a REST server. Fork of [TeangaNLP/linkingtk](https://github.com/TeangaNLP/linkingtk). |
| [elexai-auth](https://github.com/elexis-eu/elexai-auth) | Single sign-on for ELEXAI services: token validation for Python, PHP and MediaWiki |

**From ELEXIS**

| Repository | Description |
| --- | --- |
| [elexifier](https://github.com/elexis-eu/elexifier), [elexifier-api](https://github.com/elexis-eu/elexifier-api), [elexifier-pdf](https://github.com/elexis-eu/elexifier-pdf) | Dictionary conversion |
| [lexonomy](https://github.com/elexis-eu/lexonomy) | Cloud-based, open-source system for writing and publishing dictionaries |
| [dictionary-service](https://github.com/elexis-eu/dictionary-service), [elexis-rest](https://github.com/elexis-eu/elexis-rest) | The ELEXIS REST dictionary service and its schemas |
| [tei2ontolex](https://github.com/elexis-eu/tei2ontolex), [ontolex2tei](https://github.com/elexis-eu/ontolex2tei) | Conversion between TEI and OntoLex |
| [MWSA](https://github.com/elexis-eu/MWSA) | Datasets for the Monolingual Word Sense Alignment task |
| [edie](https://github.com/elexis-eu/edie) | ELEXIS Dictionary Evaluator |
| [ocd](https://github.com/elexis-eu/ocd), [word-games](https://github.com/elexis-eu/word-games), [CrossTheWord](https://github.com/elexis-eu/CrossTheWord) | Dictionary drafting (One-Click Dictionary) and crowdsourcing apps |

See [all repositories](https://github.com/orgs/elexis-eu/repositories) for the rest.

**Elsewhere**

| Repository | Description |
| --- | --- |
| [gremid/kg.elex.is](https://github.com/gremid/kg.elex.is) | Setup of the central dictionary graph, the Wikibase at [kg.elex.is](https://kg.elex.is/) |
| [insight-centre/naisc](https://github.com/insight-centre/naisc) | NAISC, the linking system behind LinkingTK |

## Contributing

Bug reports and pull requests are welcome in each repository. For questions about
the project itself, see [elex.is](https://elex.is/).

## Funding

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/elexis-eu/.github/main/profile/images/eu-co-funded-neg.png">
  <img src="https://raw.githubusercontent.com/elexis-eu/.github/main/profile/images/eu-co-funded-pos.png" alt="Co-funded by the European Union" width="300">
</picture>

ELEXAI is co-funded by the European Union under Horizon Europe, grant agreement
No 101293013 (HORIZON-INFRA-2025-01-DEV-03). It is coordinated by the
[Jožef Stefan Institute](https://www.ijs.si/).

Views and opinions expressed are however those of the author(s) only and do not
necessarily reflect those of the European Union or the European Research
Executive Agency (REA). Neither the European Union nor the granting authority
can be held responsible for them.

## Acknowledgements

ELEXIS – European Lexicographic Infrastructure (2018–2022) was funded by the
European Union's Horizon 2020 research and innovation programme under grant
agreement No 731015. ELEXAI builds on the infrastructure, tools and community
that ELEXIS established.
