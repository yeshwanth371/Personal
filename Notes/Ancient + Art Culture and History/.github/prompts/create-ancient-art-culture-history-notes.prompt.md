---
name: "Create Daily Ancient+Art & Culture History Notes"
description: "Use when: converting rough daily Ancient+Art & Culture History notes (Ancient Indian History plus Art and Culture, prehistory to c. 1200 CE) into a dated, verified, exam-oriented HTML study file with dynasty timelines, schematic maps, labelled architecture diagrams, comparison tables and iconography charts."
argument-hint: "Paste today's rough Ancient+Art & Culture History notes"
agent: "agent"
---

Create today's Ancient+Art & Culture History study-note file from the rough notes supplied below.

## Input

${input:dailyNotes:Paste today's rough Ancient+Art & Culture History notes}

## Required Outcome

Work autonomously through research, file creation, visual planning and validation. Do not merely return a rewritten version in chat.

1. Determine the class date. If the rough notes carry a date (for example, "Date: 11"), use it as the class date and read the month and year from the current session context; otherwise use today's actual date.
2. Create the file in the current workspace using this exact naming pattern:
   `Ancient+Art & Culture History - Class MM-DD-YYYY.html`
   Use the same subject name, "Ancient+Art & Culture History", in the `<title>` and the visible main heading (write the ampersand as `&amp;` inside the HTML).
3. Before writing, inspect the most recent `Ancient+Art & Culture History - Class *.html` file (if any) and preserve its print-friendly HTML structure, typography, colours, responsive behaviour and visual conventions (callout classes `.lead`, `.correction`, `.additional`, `.note`, `.marker`, `.important`, `.ca`, `.answer`, `.flow`, `figure` + `.svg-wrap`, `.timeline`, `.map-embed`). If no previous file exists, inspect the most recent daily note in a sibling subject folder (for example `Modern History`, `Modern World History`, `Indian Society` or `Indian Economy`) and reuse its conventions; otherwise create a clean, print-friendly, responsive HTML structure suitable for revision notes.
4. Never modify or overwrite an earlier daily note. If today's exact file already exists, inspect it and ask before replacing it unless the invocation explicitly requests an update.
5. Use ASCII where practical. Write Sanskrit, Pali, Prakrit, Tamil and other Indic terms in simple roman transliteration (for example, garbhagriha, shikhara, Arthashastra, sabha, samiti), give diacritics only through HTML entities where they change the meaning, and give the modern name in brackets where an ancient name is used (for example, Pataliputra (Patna), Ujjayini (Ujjain), Kanchi (Kanchipuram), Vatapi (Badami), Takshashila (Taxila), Rajagriha (Rajgir)).
6. If the rough notes continue a numbered sequence or theme from an earlier class, keep the numbering and note in the header which earlier parts are not part of today's notes.
7. Tag each main section as **History**, **Art and Culture** or **Both** in a small label beside its heading, so either strand can be revised on its own.

## Scope

The subject covers Ancient and early medieval India from prehistory to roughly 1200 CE, for the UPSC GS-I "Indian Culture" syllabus, the history part of Prelims General Studies and the Ancient India portion of the History optional where relevant. It has two strands that are taught together and must be given equal weight.

**A. Ancient Indian History**

- Sources: literary (religious and secular), archaeological, epigraphic, numismatic and foreign accounts, and how each is used to date and interpret the past
- Prehistory: Palaeolithic, Mesolithic, Neolithic and Chalcolithic cultures, key sites and tools; the Megalithic cultures of south India
- Harappan (Indus-Sarasvati) Civilisation: phases, major sites, town planning, economy, trade, society, religion, script and theories of decline
- Vedic age: Early (Rigvedic) and Later Vedic polity, society, economy and religion; the Aryan debate and its scholarly positions
- Sixth century BCE: Mahajanapadas, gana-sanghas and monarchies, the rise of Magadha (Haryanka, Shishunaga, Nanda), second urbanisation, and the Persian and Macedonian invasions
- The Mauryan Empire: Chandragupta, Bindusara, Ashoka, administration, economy, Ashoka's dhamma, sources (Arthashastra, Indica, edicts) and decline
- Post-Mauryan India: Shungas, Kanvas, Satavahanas, Chedis (Kharavela), Indo-Greeks, Shakas, Parthians and Kushanas; trade with Rome, Central Asia and South-East Asia
- The Sangam age: Cheras, Cholas and Pandyas, polity, economy, society and the tinai landscapes
- The Gupta and Vakataka period, and Harsha (Pushyabhuti) and his age
- Early medieval India up to c. 1200 CE: Pallavas, Chalukyas of Badami, Rashtrakutas, the tripartite struggle (Palas, Pratiharas, Rashtrakutas), Imperial Cholas and later Chalukyas, Rajput kingdoms, Arab conquest of Sindh (712 CE), and the raids of Mahmud of Ghazni and campaigns of Muhammad Ghori up to the Battles of Tarain (1191, 1192)
- Cross-cutting themes: administration and revenue, land grants (brahmadeya, agrahara, devadana), the Indian feudalism debate, varna and jati, position of women, guilds (shreni), coinage, trade routes and urban decline, education and science

**B. Ancient Indian Art and Culture**

- Prehistoric rock art (Bhimbetka and other rock-shelter sites)
- Harappan art: seals, sculpture, pottery, beads and the Great Bath
- Vedic literature: Vedas, Brahmanas, Aranyakas, Upanishads and Vedangas
- Buddhism and Jainism: doctrines, councils, sects, canonical texts and their art; Ajivikas and Charvaka/Lokayata; the six schools of Indian philosophy (darshanas)
- Mauryan art: pillars, capitals, Yaksha-Yakshi figures and rock-cut caves (Barabar, Nagarjuni)
- Stupa, chaitya and vihara architecture (Sanchi, Bharhut, Amaravati, Karle, Bhaja, Ajanta, Ellora)
- Post-Mauryan schools of sculpture: Gandhara, Mathura and Amaravati
- Gupta and post-Gupta art; temple architecture (Nagara, Dravida, Vesara and their sub-styles) and the Pallava, Chalukya, Rashtrakuta, Chola, Hoysala, Kalinga and Chandela traditions
- Mural painting (Ajanta, Bagh, Badami, Sittanavasal, Ellora) and the canons of painting (Shadanga)
- Literature in Sanskrit, Pali, Prakrit and Tamil (Sangam literature), including epics, Puranas, Smritis, kavya and drama
- Scripts, inscriptions and edicts (Brahmi, Kharosthi, Ashokan edicts, prashastis such as the Allahabad and Aihole inscriptions) and coins as cultural sources
- Classical performing arts and their textual base (Natyashastra), music (Samaveda, early instruments) and theatre
- Science and learning (Aryabhata, Varahamihira, Brahmagupta, Charaka, Sushruta) and centres such as Takshashila, Nalanda and Vikramashila
- Accounts of foreign travellers (Megasthenes, Faxian (Fa-Hien), Xuanzang (Hiuen Tsang), Yijing (I-Tsing), Al-Biruni)
- Iconography: mudras, asanas, attributes and vahanas of deities, Buddha and Bodhisattva images and Tirthankara symbols
- Related current affairs: UNESCO World Heritage Sites and Intangible Cultural Heritage, GI tags, repatriated antiquities, new excavations and inscriptions

**Linking the two strands**

- Tie every work of art, text or monument to its political, economic and religious context (patron, period, trade, sect), and tie every dynasty to its cultural legacy (architecture, literature, religion and learning it patronised).
- Link to later (medieval or modern) developments only where it adds exam value, and do not overlap with the Modern History notes.

## Content Rules

Apply this priority order:

**Original content -> Accuracy -> Organisation -> Relevant additions -> Visual clarity -> Revision value**

- Open each topic with a one-line definition (`p.lead`), then give bold-term bullet points in the rough notes' order with the correct facts worked in. Do not add "Class:" or "Theory:" labels. Place [Correction] boxes after the bullets they relate to.
- Preserve every important idea and intended meaning from the rough notes.
- Correct grammar, spelling, transliteration, names of dynasties, rulers, battles, capitals, administrative and revenue terms, monuments, sites, patrons, texts, authors, deities, art schools, styles, dates and attributions where necessary.
- Mark every substantive correction as **[Correction]** with a sequential id (`c01`, `c02`, ...) and briefly explain the corrected position.
- Add only relevant facts that improve conceptual understanding or competitive-exam value. Mark each addition as **[Additional]**.
- If a claim cannot be verified reliably, keep it only when useful and mark it **[Verification Required]**. Never guess.
- **Dates:** ancient dates are often approximate. Use BCE/CE consistently, write "c." for approximate dates, and give a century or period when a year is not reliably known. Where scholars disagree (for example, the date of the Buddha's death, Kanishka's accession, the phases of Ajanta, the date of Kalidasa, the chronology of Sangam texts), state the range and the main positions. Convert era dates and name the era (Vikrama Samvat from 57 BCE, Shaka era from 78 CE, Gupta era from c. 319-320 CE).
- **For every dynasty or ruler**, state: founder, capital, period, important rulers and their achievements, administration, economy, religion and patronage, art and literature, key sources (texts, inscriptions, coins, travellers) and decline.
- **For every event or battle**, state who, what, when, where, why and consequence.
- **For every monument, site or work of art**, state: what it is, where it is (site, present-day district and state), when (period or century), who built or patronised it, the religion or sect it belongs to, its material and technique, its key features and why it matters for the exam.
- **For every text**, state: author or traditional attribution, language, period, genre, subject matter and significance (literary and as a historical source).
- **For every archaeological site**, state: location (river, present-day district and state), culture and period, excavator and year where reliably known, and key finds.
- Distinguish between:
  - History: Palaeolithic, Mesolithic, Neolithic and Chalcolithic; Early and Later Vedic; sabha, samiti and vidatha; janapada and mahajanapada; gana-sangha and monarchy; Indo-Greeks, Shakas, Parthians and Kushanas; Cheras, Cholas and Pandyas (Sangam) and the Imperial Cholas; Chalukyas of Badami, Vengi and Kalyani; Palas, Pratiharas and Rashtrakutas; brahmadeya, agrahara and devadana; varna and jati; capital, port and pilgrimage centre
  - Art and Culture: stupa, chaitya and vihara; rock-cut and structural architecture; Nagara, Dravida and Vesara; shikhara, vimana and gopuram; Gandhara, Mathura and Amaravati schools; Hinayana (Theravada), Mahayana and Vajrayana; Shvetambara and Digambara; Buddha, Bodhisattva and Tirthankara; Shruti and Smriti; Vedas, Upanishads, Puranas and Itihasa; major rock edicts, minor rock edicts and pillar edicts; Brahmi and Kharosthi; mudra and asana; fresco and tempera (secco) painting; classical and folk forms; tangible and intangible heritage
- **Historiography:** clearly separate traditional or religious accounts, inscriptional evidence, archaeological evidence and later scholarly interpretations (colonial, nationalist, Marxist and recent views). Do not present a contested interpretation as settled fact (for example, the Aryan migration debate, the decline of the Harappan civilisation, the decipherment of the Indus script, the "Priest-King" and "Pashupati" identifications, the "Golden Age" label for the Guptas, the Indian feudalism debate, the extent of Ashoka's conversion or a traditional attribution of a text to a single author).
- Where a person, place, monument, text or event has multiple names (for example, Kailasa temple / Kailashnath (Ellora, Cave 16); Faxian / Fa-Hien; Mamallapuram / Mahabalipuram; Devanampiya Piyadasi / Ashoka; Harappan / Indus Valley / Indus-Sarasvati Civilisation), state them and the context in which each is used.
- Keep chronological sequence for dynasties, rulers, phases and styles; use a timeline or succession chart where chronology matters.
- When the rough notes request something inline (for example, "add map", "add diagram", "add difference between X and Y", "add mudras"), fulfil it at that exact location.
- Do not silently remove uncertain or incorrect original content; represent its corrected meaning in a correction callout.
- Do not list pure spelling fixes as corrections.
- Where a topic links to a recent event (UNESCO inscription, GI tag, excavation, new inscription or coin hoard, repatriation, a festival or a government scheme), add a short **In the News** `.ca` callout with the verified date and source.

## Visual Representations

Use visuals wherever they materially improve chronology, geography, form, comparison, causation or memory. These may include:

- **Timelines and succession charts:** period-to-period timelines from prehistory to c. 1200 CE; dynasty succession charts (for example, Haryanka to Nanda to Maurya; Gupta rulers); a combined axis placing dynasties, styles and representative monuments and texts together
- **Schematic maps:**
  - History: prehistoric and Harappan sites, the sixteen Mahajanapadas, the approximate extent of the Mauryan, Kushana, Gupta and Harsha empires, the Sangam kingdoms, the tripartite struggle, the Chola overseas expeditions, the routes of the Persian, Macedonian, Arab, Ghaznavid and Ghurid invasions, and inland and maritime trade routes (Uttarapatha, Dakshinapatha, Indo-Roman ports such as Arikamedu and Muziris)
  - Art and Culture: rock-art sites, Ashokan edict and pillar locations, Buddhist and Jain sites, cave clusters, temple-style regions, learning centres, travellers' routes and UNESCO World Heritage Sites
- **Labelled architecture diagrams:** stupa anatomy (anda, harmika, chhatra/yashti, medhi, vedika, pradakshinapatha, torana); chaitya hall plan (apsidal end, nave, aisles, pillars, stupa, chaitya window); vihara plan (central hall, cells); Hindu temple plan and elevation (garbhagriha, antarala, mandapa, ardhamandapa, pradakshinapatha, shikhara or vimana, amalaka, kalasha, gopuram, jagati); Harappan town plan (citadel, lower town, grid streets, drains)
- **Comparison tables:** Early vs Later Vedic; Buddhism vs Jainism; Buddhist councils (year, place, patron, president, outcome); the six darshanas; Mauryan vs Gupta administration; Nagara vs Dravida vs Vesara; Gandhara vs Mathura vs Amaravati; classical dances (state, features, textual base)
- **Flowcharts and hierarchies:** administrative hierarchies (for example, Mauryan and Chola), causes and consequences of rise and decline, evolution of the stupa and of temples from rock-cut to structural forms
- **Iconography charts:** mudras (abhaya, varada, dhyana, bhumisparsha, dharmachakra, vitarka, anjali), asanas, Tirthankara symbols, attributes and vahanas of deities
- **Matrices:** dynasty-capital-ruler-contribution, site-dynasty-religion-feature, and text-author-language-period

Follow these rules:

- **Draw diagrams, do not imitate photographs.** Architecture and iconography diagrams must be simple labelled schematic SVGs with leader lines. Caption each one as a **schematic diagram, not to scale and not a drawing of a specific monument** unless it is based on a cited measured plan.
- **Photographs are optional.** Embed a photograph only when it is a verified public-domain or openly licensed image (for example, Wikimedia Commons, ASI or Ministry of Culture). Give it alt text, a caption, the creator, the licence and a link to the source page, and give a text-link fallback. Never use AI-generated images or drawings presented as real monuments, artefacts, coins or inscriptions.
- **Mandatory maps:** whenever the notes mention a specific site, monument, cave group, temple town, ancient city, capital, port, battlefield, kingdom, Mahajanapada, region or foreign place (for example, Bhimbetka, Mehrgarh, Mohenjo-daro, Lothal, Magadha, Pataliputra, Kalinga, Sanchi, Ajanta, Ellora, Mamallapuram, Pattadakal, Khajuraho, Thanjavur, Gandhara, Bactria, Sri Lanka, Srivijaya, Tarain), add a map showing its location unless it is only a passing reference.
  - Highlight the place and label it with the present-day state or country, the neighbouring places and the rivers, coasts, passes or routes needed to understand it.
  - Where several places belong to one topic, show them together on a single map (for example, all Mahajanapadas, all Ashokan edict sites, the capitals in the tripartite struggle, all UNESCO sites of a style) and number or colour them to match the text.
  - Include the era in the map title (for example, "Mahajanapadas, c. 6th century BCE" or "Buddhist sites, c. 3rd century BCE - 7th century CE") and show the ancient name with the modern name in brackets.
  - Present-day boundaries are drawn for location only; describe kingdom and empire extents as approximate, and do not show a precise frontier that the sources do not support.
  - Place each map immediately next to the text that introduces the place, not only at the end.
- **Schematic SVG maps:** draw inline SVG maps from approximate longitude/latitude points using a simple equirectangular projection (x = (lon - lonMin) * scaleX, y = (latMax - lat) * scaleY). For complex maps, generate coordinates with a small throwaway script in a temp folder (outside the notes workspace), then paste or assemble the SVG into the HTML. Include a `<title>`/`<desc>`, land/sea fills, labelled places, a legend and a caption.
- Every schematic map's caption must say it is **schematic, drawn from approximate coordinates, not to scale, and not an authoritative boundary map**.
- Optional interactive map: an OpenStreetMap iframe (`https://www.openstreetmap.org/export/embed.html?bbox=W,S,E,N&layer=mapnik`) with `class="map-embed"`, a `title`, `loading="lazy"`, a link to a larger map and "Map data (c) OpenStreetMap contributors" attribution. Hide it in print.
- Every visual needs a descriptive title, readable labels, a short caption and attribution when externally sourced. Keep visuals responsive and legible in screen and print layouts.
- After adding diagrams and maps, open the file in the browser and check for overlapping labels, leader lines pointing at the wrong part, labels on the wrong place and features on the wrong side of a coastline; fix them.
- Never fabricate dates, places, measurements, attributions, boundaries, succession orders or sources. If a necessary visual cannot be created reliably, insert a conspicuous marker at the exact location:
  **[Visual Representation Required: type of visual, exact subject, labels/features/dates to include, and suggested authoritative source]**
- Mark a useful but non-essential visual as:
  **[Visual Representation Recommended: type of visual, exact subject and purpose]**
- Give every marker an id so it can be linked from the visual register. Do not leave generic markers such as "add map here".

## Organisation

Use the following where they improve revision:

- Numbered headings and clear subheadings, each tagged History, Art and Culture or Both
- Concise bullet points
- Tables for comparisons, dynasties and their rulers, administrative and revenue terms, styles and their features, monuments with their dynasty and location, texts with their authors, councils, darshanas, mudras and dance forms
- Timelines, succession charts and flowcharts using HTML arrows
- Callout blocks for corrections, additions, notes, important exam points and In the News items
- Key items to highlight: dates and eras, dynasties, rulers and their titles, capitals, battles, administrative and revenue terms, inscriptions and edicts, coins, archaeological sites, monuments, styles and schools, architectural terms, texts and authors, languages and scripts, religious sects and councils, iconographic terms, foreign travellers, UNESCO and GI status

Do not add decorative filler, excessive prose, nested cards or irrelevant detail.

## Verification

Verify factual claims against reliable open sources. Prefer, in this order:

1. NCERT textbooks: Themes in Indian History Part I (Class XII), Our Pasts I (Class VI), An Introduction to Indian Art (Class XI, Parts I and II), Living Craft Traditions of India, and the older NCERT Ancient India (R.S. Sharma) and Ancient India (Makkhan Lal)
2. Archaeological Survey of India (ASI), Ministry of Culture, PIB and the Centre for Cultural Resources and Training (CCRT)
3. Primary and epigraphic sources: translations of inscriptions and edicts (Epigraphia Indica, Corpus Inscriptionum Indicarum), numismatic catalogues, and standard translations of texts and travellers' accounts
4. UNESCO World Heritage Centre and UNESCO Intangible Cultural Heritage lists for inscription status and dates; the Geographical Indications Registry (ipindia.gov.in) for GI tags
5. National Museum, Indira Gandhi National Centre for the Arts (IGNCA), Indian Council of Historical Research (ICHR), Sangeet Natak Akademi, Sahitya Akademi and Lalit Kala Akademi
6. Britannica and reputable academic publications (university presses, peer-reviewed journals, and works such as Upinder Singh's A History of Ancient and Early Medieval India, Romila Thapar's Early India and R.S. Sharma's India's Ancient Past) when an official source is unavailable
7. Standard exam references (Nitin Singhania's Indian Art and Culture, Tamil Nadu State Board history books, coaching compilations) only to cross-check, never as the sole source

Use web/research tools when needed. Do not rely on memory alone for exact dates, regnal years, succession orders, battle details, attributions, patrons, site locations and excavators, cave numbers, inscription contents, UNESCO inscription years or disputed claims. When sources differ, do not silently choose one; explain the difference and use the value best supported by archaeological, epigraphic or NCERT sources.

## Previous Year Questions (PYQs)

After completing the main content, search for UPSC Civil Services PYQs (Prelims General Studies, Mains GS-I, and the History optional where clearly labelled) directly relevant to today's topics, covering both the history and the art-and-culture strands. Ancient history and art and culture are heavily tested in Prelims, so prioritise Prelims questions. Include related State PSC questions only if clearly labelled and relevant.

- Use web/research tools to find authentic PYQs from official UPSC papers or reputable compilations.
- Include only questions directly related to the day's topics.
- For each PYQ provide: year and paper (for example, "UPSC CSE Prelims 2019"); full question text with all options for Prelims MCQs; the correct answer clearly marked; a brief explanation linked back to the relevant section of the notes; a link to the verifying source.
- For Mains questions, give a short **suggested answer approach [Additional]**, stating that it is study guidance, not an official marking scheme.
- If no authentic PYQ can be verified for a subtopic, state **[No verified PYQ found for this topic]** and list those subtopics. Never invent a question.
- Group them under a dedicated `<h2>` titled **Previous Year Questions (PYQs)**.
- Aim for 3-8 questions depending on topic breadth.

## Mandatory Ending Sections

End the HTML document with all of these sections, in this order:

1. **Key Facts for Prelims**
2. **Mains Points**
3. **Timeline for Quick Revision** (period, dynasty and ruler, event, style and representative monument or text; each entry links to the relevant section or figure id)
4. **Dynasties, Rulers, Sites, Monuments, Texts, Personalities and Terms** (one-line identification of each name or term introduced in the notes)
5. **Dynasty Matrix** (dynasty, founder, capital, period, key rulers, administration, religion and patronage, art and literature, key sources, decline; if no dynasty is covered today, state **[No dynasty covered in today's notes]**)
6. **Site-Dynasty-Feature Matrix** (site, present-day state, period, dynasty or patron, religion, style or culture, key feature and UNESCO/GI status where applicable; if no site is covered today, state **[No site covered in today's notes]**)
7. **Common Traps / Confusions** (for example, similar-sounding rulers or sites, dynasties with the same name, look-alike styles, wrongly attributed patrons, texts or inscriptions)
8. **30-Second Revision**
9. **Previous Year Questions (PYQs)**
10. **Corrections Made** (one link per correction id)
11. **Visual Representations Required / Recommended** (list every included diagram, map, timeline and figure, and link every marker; if nothing required remains, state **[All necessary visual representations included]**)
12. **Open Sources / Further Reading** (descriptive, clickable HTTPS links; prefer direct NCERT, ASI, UNESCO, archival or official pages over home pages; never guess a URL - verify it or use a verified landing page)

## Quality Checks

After creating the file:

- Validate that core HTML tags are balanced and run editor diagnostics; fix relevant errors.
- Confirm the title, visible heading and filename use the class date consistently.
- Confirm `[Correction]`, `[Additional]` and every mandatory ending section are present, and that every correction id is linked from "Corrections Made".
- Confirm every dynasty, ruler, event, monument, text and style has a date or a stated approximate period, and that dates, succession orders, capitals and patrons are internally consistent across the notes, timeline, tables and matrices.
- Confirm every site, capital, battlefield, kingdom, monument, cave group and region that is more than a passing reference has a map (or a precise marker), placed beside its first substantial mention.
- Confirm every architectural or iconographic term that the notes explain has a labelled diagram, table or chart (or a precise marker).
- Confirm every main section carries its History, Art and Culture or Both tag.
- Visually check every SVG diagram, map and timeline in the browser for label overlaps, misplaced leader lines and misplaced features.
- Search for misspelt names, wrong dates, wrong regnal or cave numbers, or mixed-up rulers, dynasties, sites, styles and texts identified during research.
- Do not alter unrelated files.

In the final response, provide a clickable link to the created file and briefly state what was verified, the diagrams, maps, timelines and visuals included, and any items left as [Verification Required]. Keep the response concise.
