<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ELEXAI/.github/main/profile/images/elexai-logo-neg.png">
  <img src="https://raw.githubusercontent.com/ELEXAI/.github/main/profile/images/elexai-logo-pos.png" alt="ELEXAI logo" width="420">
</picture>

# ELEXAI – European Lexicographic Infrastructure for Artificial Intelligence

ELEXAI is a Horizon Europe project (June 2026 – May 2029) that rebuilds the
European Lexicographic Infrastructure ([ELEXIS](https://elex.is/)) around large
language models. It works in both directions: it uses high-quality dictionary
data to make LLMs better at understanding words and their meanings, and it uses
LLMs to make dictionaries easier to convert, link and edit.

🌐 [elex.is](https://elex.is/) · 📄 [CORDIS fact sheet](https://cordis.europa.eu/project/id/101293013)

## What we are building

This organization holds the open-source code for the ELEXAI tool ecosystem. It
aims to be one set of services that work together and share sign-in and a
common dictionary graph:

| Component | What it does | Status |
| --- | --- | --- |
| **Dictionary conversion** ([Elexifier](https://github.com/elexis-eu/elexifier)) | Converts legacy XML and PDF dictionaries to [DMLex](https://docs.oasis-open.org/lexidma/dmlex/v1.0/dmlex-v1.0.html) XML, JSON and RDF, later through a chat interface | Being extended from ELEXIS |
| **Linking** ([LinkingTK](https://github.com/ELEXAI/linkingtk), [NAISC](https://github.com/insight-centre/naisc)) | Aligns senses and entries across dictionaries and languages, links entities, disambiguates word senses | In development |
| **Central dictionary graph** ([kg.elex.is](https://kg.elex.is/)) | A multilingual Wikibase of DMLex-compatible dictionary data, mapped to Wikidata and OntoLex-Lemon | In development |
| **Dictionary editing** ([Lexonomy](https://www.lexonomy.eu/)) | DMLex support and LLM-assisted features in the Lexonomy editor | In development |
| **Single entry point** | One portal to all services and the dictionary graph | Planned |

## Repositories

| Repository | Description |
| --- | --- |
| [linkingtk](https://github.com/ELEXAI/linkingtk) | Python toolkit for entity alignment, entity linking, word sense disambiguation and word sense alignment, with a REST server. ELEXAI fork of [TeangaNLP/linkingtk](https://github.com/TeangaNLP/linkingtk). |

More components will be added here as they are developed.

## Contributing

Bug reports and pull requests are welcome in each repository. For questions about
the project itself, see [elex.is](https://elex.is/).

## Funding

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ELEXAI/.github/main/profile/images/eu-co-funded-neg.png">
  <img src="https://raw.githubusercontent.com/ELEXAI/.github/main/profile/images/eu-co-funded-pos.png" alt="Co-funded by the European Union" width="300">
</picture>

ELEXAI is co-funded by the European Union under Horizon Europe, grant agreement
No 101293013 (HORIZON-INFRA-2025-01-DEV-03). It is coordinated by the
[Jožef Stefan Institute](https://www.ijs.si/).

Views and opinions expressed are however those of the author(s) only and do not
necessarily reflect those of the European Union or the European Research
Executive Agency (REA). Neither the European Union nor the granting authority
can be held responsible for them.

## Acknowledgements

ELEXAI continues the work of
[ELEXIS – European Lexicographic Infrastructure](https://cordis.europa.eu/project/id/731015)
(2018–2022), funded by the European Union's Horizon 2020 research and
innovation programme under grant agreement No 731015. ELEXAI builds on the
infrastructure, tools and community that ELEXIS established, including
[Elexifier](https://github.com/elexis-eu/elexifier) and the other repositories of
[elexis-eu](https://github.com/elexis-eu).
