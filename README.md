# bAIk

**Open, Bahasa-first AI for Indonesian civil society, with the climate cost of every answer made visible.**

*bAIk* comes from *baik*, "good" in Bahasa Indonesia.

> **Status:** early prototype (v0.1). The prototype's answers are samples and are not yet connected to a real AI model. Footprint figures are estimates.

## What bAIk is

bAIk helps small NGOs, community organisations and social enterprises in Indonesia use AI in their own languages and registers, safely, and with its environmental cost in plain view. It builds on existing open Indonesian language models rather than training a new one, and adds three layers:

1. **Language layer:** a civil society glossary, tested prompts and evaluation sets showing where AI fails Indonesian NGOs across formal Bahasa Indonesia, donor English, regional languages and GEDSI vocabulary.
2. **Practical toolkit:** assistants for everyday NGO work: drafting proposals and reports, translating, summarising community feedback, planning research, running operations such as event checklists, and building monitoring and evaluation frameworks.
3. **Trust layer:** plain-language guidance on privacy, consent and bias, plus an energy and carbon estimate on every answer.

## Try the prototype

Open `index.html` in any web browser. You can:

- choose a task (draft a proposal, translate, summarise feedback, research, operations, monitoring and evaluation)
- choose a mode (light, standard, deep) and a server location
- see a sample answer with its estimated energy use, carbon emissions and an everyday comparison
- reply to continue the conversation in one thread, with a footprint for each turn and for the whole conversation
- watch your organisation's monthly footprint add up
- switch between Bahasa Indonesia and English

## How the footprint is estimated

Carbon (g CO₂) = energy per answer (Wh) × emissions intensity of electricity where the server runs (g CO₂ per Wh).

| Mode | Energy per answer |
| --- | --- |
| Light | 0.03 to 0.1 Wh |
| Standard | 0.16 to 0.6 Wh |
| Deep | 1.0 to 3.9 Wh |

Grid intensity: Indonesia 682 g CO₂/kWh (Ember, 2023); United States 331 g CO₂/kWh (ABB, 2025). In the working version, per-request estimates will come from [EcoLogits](https://pypi.org/project/ecologits/) for API models and [CodeCarbon](https://github.com/mlco2/codecarbon) for self-hosted models.

## Roadmap

- **Listen** (Jun to Aug 2027): recruit pilot NGOs, map registers and regional languages
- **Language layer** (Sep to Nov 2027): glossary, prompts, evaluation sets, base model comparison
- **Toolkit pilot** (Dec 2027 to Feb 2028): working assistants with the footprint meter, piloted with the cohort
- **Open release** (Mar to May 2028): all outputs published, trust and privacy guidance, handover

## Contributing

bAIk is built with the organisations that use it. Glossary entries, test cases and translations are especially welcome. Open an issue to suggest one.

## Licence

Mozilla Public License 2.0. See `LICENSE`.

## Contact

Kartini (Karin) Sunityo
