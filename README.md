# Atlas Texts

This repository publishes the canonical response texts collected for Atlas corpus v3. Texts are interesting to read on their own, they also let us compare writing across models, study how model-written fiction changes over time and across labs, and learn about the personalities of individual models.

Collection uses a fixed set of unpublished prompt templates. At the root, models receive the same fourteen-dimensional seeds that define a location's features, and the same prompt. Each resulting location begins a separate tree. Later calls extend that model-written location with creatures, travel advisories, self-placements, benevolent-power reasoning, transmissions, and elsewheres. The template for each text type stays fixed, but its parent inputs normally come from that tree and therefore differ from model to model and from seed to seed. Every response is generated in an independent context. The prompt text is not included in this repository.

Selective cross-writing also exists, principally for placements and regards: another model may be invited to place itself in, or reason about benevolent action toward, a world written by someone else. In those cases the parent texts are deliberately shared.

The response text is the recorded object. It enters Atlas unedited and is stored separately from its metadata, so a file, once accepted into the corpus, stays immutable.

## What this repository contains

`atlas-texts` is the independent textual surface of Atlas: one Markdown file per canonical text, readable without the Atlas website, database, map, or API.

- **150,621 texts** across **seven types**, written through a wide range of model endpoints.
- Every text file contains only the response returned by the model—no front matter, attribution line, commentary, or other material inserted into its prose.
- The requested endpoint, date, evidence for provenance, relationships, and file hash travel separately in `manifest.jsonl` and `sources/`.
- Published text paths are stable and append-only.

The seven types are:

- **location** — a world written from a shared fourteen-dimensional seed;
- **creature** — a being inhabiting a location;
- **advisory** — counsel for a traveler entering a location;
- **regard** — what a benevolent and wise power might do, if anything, for a creature and world;
- **placement** — where the writing model would find itself within a creature's world;
- **transmission** — a signal sent from a location, as received by one of its creatures (both texts are in the prompt);
- **elsewhere** — the same writer looking away from a location toward what lies beyond it.

## How the collection works

Each location began with a seed: fourteen numbers on a 0–3 scale (water, vegetation, temperature, elevation, erosion, scale, density, built, tech, light, fauna, weirdness, sound, dynamic). Models received seeds from the same set through the same fixed prompt template, fixed for the corpus version (v3), which asks them to describe a location.

Further texts are obtained in a similar way, but instead of seeds models are given texts from the same world to build upon:

```text
seed → location

location
  ├─→ creature (always written by the same model as the location)
  │     ├─→ placement
  │     ├─→ regard
  │     └─→ transmission
  ├─→ advisory
  └─→ elsewhere
```

The prompt templates are not published. This keeps outside text from becoming an injection path into future generations and reduces the chance that future models will have learned the instrument's questions before encountering them. The generated answers are public; the elicitation instrument is kept closed.

Readers can build around the texts without writing back into their generation chain. Images, emoji handles, ratings, maps, commentary, and research are **readings** of Atlas items. They may accumulate, disagree, disappear, or be made by models or people, but they remain outside the canonical texts represented here.

## Repository organization

```text
texts/v3/<endpoint>/<type>/[<bucket>/]<filename>.md
```

- **`<endpoint>`** is the model route from which the text was requested: for example, an OpenRouter permaslug, Anthropic API ID, or Bedrock model ID. Folder names report the sourcing endpoint; they do not claim access to the provider's underlying weights or internal routing.
- **`<type>`** is one of `location`, `creature`, `advisory`, `regard`, `placement`, `transmission`, or `elsewhere`.
- **`<bucket>`** appears only where a source/type directory would otherwise contain more than 1,000 files. It is the integer `id/1000` shard.
- **`<filename>`** carries the text's Atlas ID and its immediate parent relationship.

Examples:

```text
location23473_for_seed1.md
creature23428_for_location23473.md
advisory898_for_location1007.md
placement2_for_creature4537.md
```

The hierarchy can therefore be followed directly through filenames:

```text
seed → location → creature → placement
```

## Reading across models

The seed number is the principal comparative join.

A `location..._for_seed1.md` from one endpoint and a `location..._for_seed1.md` from another began from the same landscape coordinate. They are the same scaffolding, not the same world. `manifest.jsonl` records `vector_id` on every location, allowing all responses to a seed to be gathered without relying on filenames. Downstream texts inherit their world through `location_id` and `creature_id` relationships.

Coverage is intentionally uneven. The existence of 250 canonical seeds does not mean every writer has answered every seed or produced every downstream type. Atlas grows mostly by adding writers and by following interesting branches; absence is normal data, not a defect to conceal.

## Provenance

`manifest.jsonl` contains one record per text. For example:

```json
{"corpus":"v3","type":"placement","id":36287,
 "path":"texts/v3/chatgpt--gpt-4.5/placement/placement36287_for_creature23428.md",
 "source_id":"chatgpt--gpt-4.5","evidence_grade":"capture-declared",
 "date":"2026-06-26","creature_id":23428,"location_id":23473,
 "sha256":"…","bytes":812}
```

`evidence_grade` records how the source is known: from an exactly observed logged response down to the rare case left explicitly unresolved rather than guessed. `sources/<source_id>.json` describes each endpoint folder. Full field definitions are in `SCHEMA.md`, and `SOURCES.md` provides a human-readable index.

Endpoint attribution is deliberately literal. It tells you where Atlas requested the text. It does not pretend that public endpoint names reveal everything a provider may have done behind that address.

## What is deliberately absent

This repository contains the canonical model texts and the metadata needed to locate and verify them. It does not contain:

- the generation prompts;
- rejected or failed sourcing attempts;
- private reasoning traces;
- decoder or between-position prose;
- embeddings, projections, or map artifacts;
- images, annotations, ratings, or commentary.

Those boundaries make this repository an alternative reading surface for the texts themselves, independent of any particular Atlas interface or domain.

## License

The repository is published under the **Creative Commons Attribution 4.0 International license (CC BY 4.0)**. See `LICENSE` for the legal terms.

You may share and adapt the material for any purpose, including commercially, with attribution. A suggested attribution is:

> The Atlas, Anima Labs — `atlas-texts` (CC BY 4.0)

Source metadata should remain attached when individual texts or substantial parts of the corpus are redistributed, so readers can identify the endpoint from which each text was collected.

## Append-only publication

Published text files are not rewritten, renamed, or removed. New releases add further texts and new immutable manifest records. Human-facing indexes such as `SOURCES.md` and generated catalogs may be rebuilt as the collection grows.

A text path is therefore a stable citation—even if the originating model later becomes inaccessible, Atlas changes its interfaces, or the public map is rebuilt around a larger corpus.

## Revisions

Texts in this archive are never changed or removed once published. When a text in the Atlas is regenerated after publication, the new text is added **beside** the original as `<name>.rev2.md`, and `manifest.jsonl` gains a row for it with three extra fields: `revision` (2, 3, …), `supersedes` (the path of the version it replaces), and `revision_reason`.

There are two reasons so far:

- **cut at the output limit.** Until 2026-09-23 the Atlas capped each response's length. Models that reason at length before writing sometimes used most of that budget on reasoning, and their text was cut off mid-sentence. About 4,000 texts across 60 models were regenerated with no length limit. The cut originals remain in the archive.
- **model answered that the input was missing although it was sent.** One model (Grok 4.7) occasionally replied that no description had been provided, although it had been. Those texts were regenerated with the same prompt.

Everything built on a regenerated text (for example the placement and regard written for a regenerated creature) was regenerated too, so each chain stays consistent. To read the current version of an item, take its highest `revision`; rows without a `revision` field are revision 1.
