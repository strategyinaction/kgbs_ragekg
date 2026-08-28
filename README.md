# A Two-Stage Pipeline for Knowledge Graph-Driven Business Strategy

Companion resources for the paper of the same name, presented at **RAGE-KG 2026** — the 3rd
International Workshop on Retrieval-Augmented Generation Enabled by Knowledge Graphs,
co-located with the International Semantic Web Conference (ISWC) 2026 in Bari, Italy,
25–26 October 2026. Proceedings: CEUR-WS.

**Authors** — Lucia Siciliani, Eleonora Ghizzota, Alex Jordan, Alessandro Petruzzelli,
Giuseppe Spillo, Pierpaolo Basile, Davide Sola, Pasquale Lops, Giovanni Scarso Borioli,
Giovanni Semeraro. University of Bari Aldo Moro and 3 Horizons.

## What is in this repository

| Path | What it is |
|---|---|
| [`questions/evaluation-questions.md`](questions/evaluation-questions.md) | The 18 evaluation questions, grouped by category |
| [`questions/reference-answers.md`](questions/reference-answers.md) | The expert-written reference answers, one per question |

The benchmark is eighteen questions about a single organisation, written by a domain expert
together with the reference answers, in six categories of increasing inferential demand:
factual retrieval, synthesis, multi-hop reasoning, contradiction and tension, application of
strategy frameworks, and cross-domain reasoning.

## The case: Maison Clémont

The evaluation uses **Maison Clémont**, a food-and-beverage group. It is a teaching case
adapted from a real 3 Horizons client engagement, and it exists because a realistic strategy
corpus needs what real ones have — interviews that contradict each other, market reports of
uneven quality, financial exhibits and a draft strategy — and no public corpus has that shape.
It comprises a case narrative, fourteen executive-interview transcripts, financial and sales
exhibits, marketing reports and an internal strategy document.

**The document corpus is not published here.** It is client-derived. It is available on
request, along with the knowledge graph — see below.

## Available on request

Two further resources sit outside this repository. Both are available for research and
teaching use, on the condition that they are not redistributed.

| Resource | Request from |
|---|---|
| A dump of the knowledge graph as evaluated | Lucia Siciliani, `lucia.siciliani@uniba.it` |
| The Maison Clémont document corpus | Alex Jordan, `ajordan@3horizons.com` |

## What is not released

| Not released | Why |
|---|---|
| Pipeline implementation | Proprietary; part of a commercial product under development |
| The strategy specification, in full | Proprietary; 3 Horizons' methodology is the firm's core intellectual property |
| Core prompt templates | As above; their release is tied to the source code |

## Citation

```bibtex
@inproceedings{siciliani2026twostage,
  title     = {A Two-Stage Pipeline for Knowledge Graph-Driven Business Strategy},
  author    = {Siciliani, Lucia and Ghizzota, Eleonora and Jordan, Alex and
               Petruzzelli, Alessandro and Spillo, Giuseppe and Basile, Pierpaolo and
               Sola, Davide and Lops, Pasquale and Scarso Borioli, Giovanni and
               Semeraro, Giovanni},
  booktitle = {Proceedings of the 3rd International Workshop on Retrieval-Augmented
               Generation Enabled by Knowledge Graphs (RAGE-KG 2026), co-located with
               the International Semantic Web Conference (ISWC 2026)},
  series    = {CEUR Workshop Proceedings},
  publisher = {CEUR-WS.org},
  year      = {2026},
  address   = {Bari, Italy}
}
```

## Licence

The questions and reference answers are released under CC BY 4.0. The Maison Clémont corpus is
not covered by that licence and is made available on request under separate terms.

## Contact

- The paper, and the knowledge graph — Lucia Siciliani, `lucia.siciliani@uniba.it`
- The Maison Clémont case study — Alex Jordan, `ajordan@3horizons.com`
