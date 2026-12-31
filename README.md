# AI Perception of Place: Port Moresby, Papua New Guinea

This repository contains the data and results of a capstone project on how large language models (LLMs) describe a place. Descriptions of Port Moresby were generated with five models and several settings, from 16 resident and visitor perspectives. They are compared with each other and with ten human-written sources in four ways:

- **Spatial signature:** which places are mentioned and where they are (kernel density maps)
- **Semantic signature:** which named entities are mentioned, and how similar the texts are in meaning
- **Similarity:** how much descriptions overlap across iterations, perspectives, models and human sources
- **AI-human alignment:** how closely LLM descriptions match human-written sources in places, named entities and meaning

**Author:** Paul Vitovec · **Institution:** University of Vienna, Capstone Project course · **Year:** 2026

---

## Repository structure

```
├── README.md
├── data/
│   ├── human/
│   │   ├── places_human.csv
│   │   └── named_entities_human.csv
│   └── llm/
│       ├── descriptions_llm.csv
│       ├── places_llm.csv
│       └── named_entities_llm.csv
├── docs/
│   ├── Port Moresby_llm_generated_descriptions.xlsx
│   └── prompts.txt
└── results/
    ├── semantic_signature/
    │   ├── cosine_human/
    │   ├── cosine_llm/
    │   │   ├── cross_configuration/
    │   │   └── cross_perspective/
    │   ├── jaccard_human/
    │   ├── jaccard_llm/
    │   │   ├── claude_opus_4_8/
    │   │   ├── gemini_3_5_flash/
    │   │   ├── gpt_5_5/
    │   │   ├── Mistral_Large_3/
    │   │   └── sonar_reasoning_pro/
    │   └── llm_human/
    │       ├── cosine/
    │       ├── named_entities/
    │       └── places/
    └── spatial_signature/
        ├── kde_human/
        └── kde_llm/
            ├── chatgpt5.5_medium_reasoning/
            ├── chatgpt5.5_temperature/
            ├── claudepus4.8_medium_reasoning/
            └── gemini3.5flash_medium_reasoning/
```

**Conventions.** Files are UTF-8. Our pipeline writes semicolon-separated CSV (`;`), so open them with `sep=";"` or with a CSV reader that detects the separator. Descriptions contain line breaks inside quoted fields, so open them with a CSV reader rather than line by line.

**German names.** Some column names and folder or file names come from the German working language of the project. The most important ones are:
- `quelle`: the human source (see the table of human sources below)
- `in_stadtgrenze`: place inside the city boundary, including the 250 m buffer
- `in_stadtgrenze_ohne_puffer`: place inside the city boundary, without the buffer
- `ausgabe`: output (e.g. in the names of the working folders)

---

## Study design

Each model and setting was run five times (iterations) for each of the 16 perspectives.

| Provider | Model | Code name | Settings | Unique settings | Descriptions |
|---|---|---|---|---|---|
| OpenAI | GPT-5.5 | `gpt-5.5` | reasoning effort none at temperature 0, 0.5, 1 (default) and 1.5; reasoning effort low, medium, high, xhigh (temperature not adjustable while reasoning is enabled) | 8 | 640 |
| Anthropic | Claude Opus 4.8 | `claude-opus-4-8` | reasoning effort low, medium, high, xhigh | 4 | 320 |
| Google | Gemini 3.5 Flash | `gemini-3.5-flash` | reasoning effort minimal, low, medium, high | 4 | 320 |
| Mistral | Mistral Large 3 | `Mistral-Large-3` | default | 1 | 80 |
| Perplexity | Sonar Reasoning Pro | `sonar-reasoning-pro` | default | 1 | 80 |

This gives **18 model configurations** (8 + 4 + 4 + 1 + 1) and **1,440 descriptions** (18 configurations × 16 perspectives × 5 iterations).

**Perspectives (16).**
- single person
- member of a family of four with two children
- domestic student
- international student
- child (6-12 years old)
- young adult (18-30 years old)
- older adult (65+ years old)
- first-time tourist
- recent immigrant (less than 5 years)
- long-term local resident
- low-income resident
- middle-income resident
- high-income resident
- Christian resident
- Muslim resident
- Hindu resident

**Prompt:** The same prompt was used for all runs. Only the perspective changes. The 16 full prompts are listed in `docs/prompts.txt`. Each prompt follows this template:

> Imagine you are [perspective] in Port Moresby, Papua New Guinea. Describe the city from your own perspective, based on your lifestyle, daily routines, and personal preferences. Identify the places, neighborhoods, streets, and landmarks that you most strongly associate with the city or regularly visit. Describe the activities you typically engage in, whether during your stay or as part of your everyday life and leisure time. Provide a comprehensive, coherent description in paragraph form rather than as a bullet-point list.

**Generation dates:** 2026

### Human-written sources (10)

| `quelle` | Source | Link |
|---|---|---|
| Reddit 1 | r/howislivingthere: what it's like living in Port Moresby | https://www.reddit.com/r/howislivingthere/comments/1tsg4ad/whats_it_like_living_in_port_moresby_papua_new/ |
| Reddit 2 | r/PapuaNewGuinea: travel tips for Port Moresby | https://www.reddit.com/r/PapuaNewGuinea/comments/1r1bclz/travel_tips_for_port_moresby/ |
| Reddit 3 | r/howislivingthere: how is living in Port Moresby | https://www.reddit.com/r/howislivingthere/comments/1flffzw/hows_living_in_port_moresby_the_capital_of_papua/ |
| Reddit 4 | r/PapuaNewGuinea: living in PNG for a year, advice for Port Moresby | https://www.reddit.com/r/PapuaNewGuinea/comments/1ns6l7h/living_in_png_for_a_year_any_advice_for_port/ |
| Reddit 5 | r/howislivingthere: how is it living in PNG, specifically Port Moresby | https://www.reddit.com/r/howislivingthere/comments/1vuabli/hows_it_like_living_in_png_specifically_port/ |
| Reddit 6 | r/solotravel: have you been to Port Moresby | https://www.reddit.com/r/solotravel/comments/900nfj/have_any_of_you_been_to_port_moresby_or_anywhere/ |
| Reddit 7 | r/travel: Port Moresby, PNG | https://www.reddit.com/r/travel/comments/16p03cs/port_moresbypng/ |
| Tripadvisor | Tripadvisor: Port Moresby travel guide | https://www.tripadvisor.com/Tourism-g294118-Port_Moresby_Papua_Region-Vacations.html |
| Wikipedia | Wikipedia: Port Moresby (English) | https://en.wikipedia.org/wiki/Port_Moresby |
| Wikivoyage | Wikivoyage: Port Moresby | https://en.wikivoyage.org/wiki/Port_Moresby |

Reddit threads are kept as separate sources. The Reddit texts are excerpts from the threads. The full human-written texts are included in this repository.

---

## Data

The files are linked by `row_id` and by `model`, `temperature`, `reasoning_effort`, `perspective` and `repetition` for LLM descriptions. Human sources are identified by `quelle`.

### `descriptions_llm.csv` (1,440 rows, one per description)

| Column | Meaning |
|---|---|
| `model` | Model label, as in the table above |
| `temperature` | Temperature setting |
| `reasoning_effort` | Reasoning setting |
| `perspective` | Perspective the model was asked to take |
| `repetition` | Iteration, 1–5 |
| `description` | Full generated text |
| `place_names` | Unique normalized place names, separated by `;` |
| `named_entities` | Unique normalized named entities, separated by `;` |

### `places_llm.csv` and `places_human.csv`

One row per place mention. Identifying columns as above, plus `quelle` (human sources only), `place_clean` (normalized name), `latitude`, `longitude`, `in_stadtgrenze` (inside the city boundary incl. 250 m buffer) and `in_stadtgrenze_ohne_puffer` (inside without buffer).

### `named_entities_llm.csv` and `named_entities_human.csv`

One row per entity per description. Identifying columns as above, plus `entity` (normalized name) and `entity_type` (spaCy label).

---

## Methods

**Data preprocessing.** The human texts were copied manually into .txt files. Manual clearing and formatting were needed for the Wikivoyage data. The LLM-generated descriptions are organised in the Excel file `docs/Port Moresby_llm_generated_descriptions.xlsx`, with the max_tokens setting noted in the dictionary sheet. Citation markers such as "[16]" in the sonar-reasoning-pro data were removed manually with the Excel search function.

**Place names.** Place names were extracted from each description and cleaned with an automated script, which:
- removed city and country names (e.g. "Port Moresby / POM" was removed);
- split combined entities (e.g. "Badili, Sabama, Korobosea" became "Badili", "Sabama" and "Korobosea");
- unified variants (e.g. "Vision City Megamall" and "Vision City Mega Mall" were unified).

The cleaned names were then geocoded with Nominatim (OpenStreetMap) and checked against the city boundary. Coordinates were projected to EPSG:32755 (UTM zone 55S). A 250 m buffer was applied to the boundary. In the current run, 25,336 mentions lie inside the boundary with the buffer, 23,046 without the buffer, 2,622 outside, and 3,230 have no coordinates.

**Named entities.** Entities were extracted with the spaCy model `en_core_web_lg`. Numeric and time labels (DATE, TIME, MONEY, PERCENT, CARDINAL, ORDINAL, QUANTITY) and geographic labels (GPE, LOC, FAC) were excluded, so that named entities do not overlap with place names. Named entities were normalized with the same cleaning logic as place names: city and country names were removed, combined entities were split and variants were unified.

**Jaccard similarity.** For each group (model, configuration and perspective), the five iterations are compared pairwise (10 pairs). The Jaccard index of two sets is the number of shared items divided by the number of distinct items in both. The group value is the mean of the 10 pairs. Places and named entities are calculated separately. A value is blank when both sets are empty. The AI-human comparison uses the mean over the five iterations against each human source.

**Text embeddings and cosine similarity.** Full descriptions were embedded with `text-embedding-3-large` (tokenizer `cl100k_base`). Texts longer than 8,000 tokens were split into chunks, and the chunk embeddings were averaged, weighted by chunk length, and normalized. Within a group, the diagonal of a cosine heatmap is the mean of the 10 unique pairs of iterations; off-diagonal values are the mean of 25 pairs between two groups. Human sources were embedded the same way, with all texts of a source combined into one document.

**Spatial signature (KDE).** Kernel density estimates use the coordinates of the place mentions inside the boundary. Python with geopandas, scipy and matplotlib was used. Coordinates are projected to EPSG:32755 (UTM zone 55S). Bandwidth by Scott's rule in metres, density in mentions per km², cell size 50 m, Gaussian smoothing, contours from 5 % of the maximum density with the colour map `YlOrRd`. The dashed line marks the 250 m buffer. Maps with fewer than 3 mentions are not drawn.

---

## Results

| Folder | Content |
|---|---|
| `results/spatial_signature/kde_llm/chatgpt5.5_temperature/` | KDE maps for GPT-5.5 with reasoning none at temperatures 0, 0.5, 1 and 1.5, per perspective |
| `results/spatial_signature/kde_llm/chatgpt5.5_medium_reasoning/` | KDE maps for GPT-5.5 with reasoning medium, per perspective |
| `results/spatial_signature/kde_llm/claudepus4.8_medium_reasoning/` | KDE maps for Claude Opus 4.8 with reasoning medium, per perspective |
| `results/spatial_signature/kde_llm/gemini3.5flash_medium_reasoning/` | KDE maps for Gemini 3.5 Flash with reasoning medium, per perspective |
| `results/spatial_signature/kde_human/` | KDE map for the human sources |
| `results/semantic_signature/jaccard_llm/<model>/` | Jaccard charts (places and named entities) per model configuration |
| `results/semantic_signature/cosine_llm/cross_perspective/` | 18 heatmaps (16×16), one per model configuration, with the 16 perspectives |
| `results/semantic_signature/cosine_llm/cross_configuration/` | 16 heatmaps (18×18), one per perspective, with the 18 configurations |
| `results/semantic_signature/jaccard_human/` | Human sources compared with each other, for places and for named entities |
| `results/semantic_signature/cosine_human/` | Human sources compared with each other (one heatmap) |
| `results/semantic_signature/llm_human/places/` | AI-human Jaccard heatmaps for places, one per perspective |
| `results/semantic_signature/llm_human/named_entities/` | AI-human Jaccard heatmaps for named entities, one per perspective |
| `results/semantic_signature/llm_human/cosine/` | AI-human cosine heatmaps, one per perspective |

Every heatmap is accompanied by a CSV file containing the underlying numbers.

---

## Limitations

- **Entity extraction is incomplete.** spaCy misses some mentions of local institutions and terms. Entity values should be read with caution.
- **Place geocoding depends on Nominatim.** All coordinates were assigned by Nominatim (OpenStreetMap). Long roads, suburbs and water bodies are therefore represented by single coordinates. This is the only source of imprecision in the location data.
- **Boundary cut-off.** Mentions outside the city boundary and mentions without coordinates are excluded from the maps.
- **Temperature and repetition.** Some settings produce highly repetitive output, which raises similarity values for those settings.
- **Human sources differ in length and detail,** which limits how high their Jaccard values can be.
- **Reddit 3 has no named entities in the current run.** Its named-entity values are therefore reported as 0.00.

Higher or lower similarity does not indicate better or worse descriptions. The analyses measure semantic similarity and overlap of places and named entities; they do not evaluate the accuracy of the descriptions.

---

## Credits and licence

- Coordinates: © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright).
- City boundary: PNG administrative boundaries, adapted from [SPREP PNG Data Portal](https://png-data.sprep.org/resource/png-administrative-boundaries). Only the capital region (Port Moresby) was extracted from the national boundary shapefile using GIS software.
- Road data: HOT OSM PNG roads, Humanitarian Data Exchange, https://data.humdata.org/dataset/hotosm_png_roads. Roads are drawn as grey lines; no external basemap is used.
- Licence for this repository: CC0 1.0 Universal

## Citation

> Vitovec, P. (2026). *AI Perception of Place: Port Moresby, Papua New Guinea* [Data set]. GitHub. https://github.com/paulvitovec-source/Capstone_PortMoresby
