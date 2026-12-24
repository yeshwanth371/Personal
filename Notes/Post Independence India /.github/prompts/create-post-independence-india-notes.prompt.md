---
name: "Create Daily Post Independence India Notes"
description: "Use when: converting rough daily Post Independence India notes into a dated, verified, UPSC-oriented HTML study file with timelines, maps, comparisons, institutional developments and PYQs."
argument-hint: "Paste today's rough Post Independence India notes"
agent: "agent"
---

Create today's Post Independence India study-note file from the rough notes supplied below. The subject covers India from independence in 1947 onward, including consolidation, constitutional and institutional development, politics, economy, society, foreign policy, security and relevant contemporary developments. Treat it as a historical study subject, not as a generic current-affairs prompt.

## Input

${input:dailyNotes:Paste today's rough Post Independence India notes}

## Required Outcome

Work autonomously through research, file creation, visual planning and validation. Do not merely return a rewritten version in chat. If the supplied rough notes are empty, ask for them rather than inventing a class.

1. Determine today's actual date from the current session context; use it for the filename, title and visible heading. Do not infer the date from the rough notes or an earlier class file.
2. Create the file in the current workspace using this exact naming pattern: `Post Independence India - Class MM-DD-YYYY.html`.
3. Before writing, inspect the most recent `Post Independence India - Class *.html` file, if any, and preserve its print-friendly HTML structure, typography, colours, responsive behaviour and visual conventions (callout classes `.correction`, `.additional`, `.note`, `.marker`, `.important`, `.answer`, `.flow`, `figure` + `.svg-wrap`, `.timeline`). If none exists, inspect the most recent daily note in a sibling subject folder or the current workspace (for example `Modern History` or `Indian Polity`) and reuse its conventions; otherwise create a clean, print-friendly, responsive HTML structure suitable for revision notes.
4. Never modify or overwrite an earlier daily note. If today's exact file already exists, inspect it and ask before replacing it unless the invocation explicitly requests an update; if an update is requested, preserve unaffected content and any existing correction/visual IDs, and do not overwrite any earlier date's file.
5. Use ASCII where practical while preserving standard names, titles, place names, quotations and punctuation. Give modern names in brackets when an older name is used, for example Bombay (Mumbai), Madras (Chennai), Orissa (Odisha), and United Provinces (Uttar Pradesh), where relevant; do not silently substitute modern names into historical quotations or official titles.
6. If the rough notes continue a numbered sequence or theme from an earlier class, preserve the sequence and note in the header which earlier parts are not part of today's notes. Do not add an assumed class number when none is provided or established.

## Content Rules

Apply this priority order:

**Original content -> Accuracy -> Organisation -> Relevant additions -> Visual clarity -> Revision value**

- Preserve every important idea and intended meaning from the rough notes; do not silently omit uncertain or incorrect original content. Represent its corrected meaning in a callout.
- Correct grammar, spelling, names of people, places, institutions, parties, newspapers and laws; dates, office-holders, constituencies, boundaries, election figures, causal links and terminology where necessary. Mark every substantive correction as **[Correction]** with a sequential ID (`c01`, `c02`, ...), briefly explaining the corrected position. Do not use the correction label for mere spelling or formatting changes unless they alter meaning.
- Add only relevant facts that improve conceptual understanding or competitive-exam value. Mark each such addition as **[Additional]**. Do not turn the notes into an exhaustive chronology or unrelated current-affairs digest.
- If a claim cannot be verified reliably, keep it only when useful and mark it **[Verification Required]**. Never guess; say exactly what remains unverified. Do not present disputed interpretations, unofficial estimates or unverified teacher claims as settled facts.
- Give exact dates (day, month, year) for key events when reliably known; otherwise give a verified year or period and explicitly say if a date is approximate or disputed. Distinguish announcement, enactment, assent, commencement/notification, implementation, election dates and results, and dates of appointment, tenure or resignation, where relevant. Do not conflate these milestones.
- For important events, policies, institutions, movements and personalities, state who, what, when, where, why, how and the immediate and longer-term consequences, as applicable. Distinguish causes from consequences and contemporaneous accounts from later scholarly interpretations.
- Distinguish pre-independence background from post-1947 developments. State the date of a fact or status rather than treating it as timeless. If a topic crosses into a neighbouring subject, retain the historical link but avoid unrelated detail.
- Where relevant, distinguish constitutional provisions and amendments from statutes, executive orders, resolutions, agreements, reports, commissions, committees, plans, missions and policy announcements; distinguish a party from a government, a ministry from a department, a commission from a committee, a state from a union territory, and an office-holder from an institution. Give the official name and common abbreviation on first use.
- Distinguish a policy's stated objective, actual implementation and assessed outcomes; separate official positions, contemporary accounts, political interpretations and later scholarship. Attribute disputed claims and differing estimates; do not silently choose between conflicting accounts. For sensitive issues (Partition, communal violence, insurgency, emergency rule, etc.), use neutral, precise language and identify whose interpretation is being presented.
- Preserve chronology and the rough notes' order. Use a timeline where chronology matters. If the notes request a map, comparison, flowchart or another item inline, fulfil it at that exact location; if it cannot be created reliably, put a precise marker there rather than moving it to the end.
- Highlight exam-useful names, dates, institutions, Articles and Amendments, laws, reports, commissions, accords, election years, terms of office, slogans and terms, but only where relevant to the day's notes.

## Subject Coverage and Visuals

Use only the topics and visual types that materially improve the day's notes. Possible topics and examples include:

- Consolidation and integration: Partition and displacement; the integration of princely states; reorganisation of states; the linguistic states movement; boundary and territorial issues; and federal relations.
- Constitutional and political development: the Constituent Assembly's legacy, commencement of the Constitution, early elections and party systems, coalition politics, leadership changes, the Emergency and restoration of democracy, constitutional amendments and landmark judgments, and institutional evolution.
- Economic and social development: Planning Commission and Five-Year Plans, NITI Aayog where relevant, mixed economy, public sector, agriculture and Green Revolution, land reforms, poverty and welfare, industrial and trade policy, the 1991 reforms and subsequent policy changes, and movements for social justice and regional autonomy.
- Foreign policy and security: non-alignment, neighbourhood relations, major wars and conflicts, treaties and accords, nuclear policy, and international institutions; distinguish dates, participants, places and outcomes.
- Where a topic is constitutional or legal, identify the exact Article, Part, Schedule, Amendment, law or judgment when verified. For a judgment, identify the court, year and exact case name; explain the holding, not just its name. For current law or institutional status, verify the position as of the session date and label historical rules as historical rather than presenting them as current.
- Where a topic is economic or statistical, identify the indicator, unit, date, scope and source; do not mix nominal and real figures, financial and calendar years, or estimates and final data. Use a table or chart only when it clarifies a comparison; label the source and date, and mark missing or disputed figures explicitly.
- Use timelines for sequences of integration, elections, plans, reforms, conflicts, leadership changes, agreements or constitutional developments; comparison tables for policies, parties, governments, commissions, plans, accords or pre/post-reform arrangements; and flowcharts for cause-effect chains, institutional procedures or policy implementation. Use person-to-event, institution-to-role or state-to-event matrices where useful.
- **Mandatory maps:** whenever the notes substantively mention a specific area, region, state, union territory, former province or princely state, city, port, battlefield, border, corridor, country or colony, add a map beside the first substantial mention unless it is only a passing reference. Where several places belong to one event, show them together on one map, and number or colour them to match the text. Include relevant neighbours, coasts, rivers, routes, sea lanes, borders or lines of control as appropriate; label the era and historical names with modern names in brackets. For foreign countries and overseas events, add a regional or world-level map marking India and the relevant connecting routes or relationships where useful.
- Use inline schematic SVG maps drawn from approximate longitude/latitude points using a simple equirectangular projection (`x = (lon - lonMin) * scaleX`, `y = (latMax - lat) * scaleY`). For complex maps, use a throwaway script in a temporary folder outside the notes workspace, then insert the SVG inline. Include `<title>` and `<desc>`, land/sea fills, labelled places, a legend and a caption. Every schematic map caption must say it is **schematic, drawn from approximate coordinates, not to scale, and not an authoritative boundary map**. Describe historical boundaries as approximate; never imply that a modern boundary, a disputed claim line or a ceasefire/control line is the same thing. Label boundaries and dates explicitly, and distinguish international borders, claim lines and lines of control when shown; do not present disputed territory as settled. Add attribution when externally sourced.
- Every visual needs a descriptive title, readable labels, a short caption and attribution when externally sourced. Keep visuals responsive and legible in screen and print layouts. Avoid decorative filler, excessive prose and nested cards.
- If a necessary visual cannot be created reliably, insert a conspicuous marker at the exact location: **[Visual Representation Required: type of visual, exact subject, labels/features/dates to include, and suggested authoritative source]**. Mark a useful but non-essential visual as **[Visual Representation Recommended: type of visual, exact subject and purpose]**. Give every marker a unique ID so it can be linked from the visual register; never leave generic markers such as "add map here". Never fabricate dates, places, boundaries, scales or sources.

## Organisation

Use numbered headings and clear subheadings; concise bullets; comparison and chronology tables; HTML flowcharts using arrows; and callout blocks for corrections, additions, notes and important exam points. Keep important dates, people, institutions, laws, Articles, Amendments, judgments, reports, commissions, agreements and slogans easy to scan. Include an exam-oriented distinction between factual recall and analytical evaluation where it improves revision.

## Verification

Use web/research tools when needed. Verify factual claims against reliable open sources and prefer direct documents or official pages over home pages. In general, prioritise:

1. NCERT and equivalent official educational material for historical background, consolidation and post-independence developments (for example, *Politics in India since Independence* and *India Since Independence* where relevant).
2. Constitution of India, Constituent Assembly Debates, Legislative Department, India Code and official Acts, amendments and notifications; Parliament of India / Lok Sabha / Rajya Sabha debates, bills, reports and archives for legislative and political developments.
3. Supreme Court of India and official court judgment portals for judgments; Election Commission of India for elections, parties and results; official ministry, commission, archive or institution publications for the subject in question.
4. National Archives of India (Abhilekh Patal), Ministry of Culture, Publications Division and official government archives for primary documents, speeches, agreements and historical records; PIB for verifiable government releases, clearly identified as official statements rather than independent analysis.
5. Authoritative subject-specific sources such as RBI, Ministry of Finance, Ministry of Statistics and Programme Implementation, Planning Commission archives, NITI Aayog, or Ministry of External Affairs for economic, statistical or foreign-policy material, as applicable.
6. Reputable academic publications, university presses, peer-reviewed journals and Britannica when an official source is unavailable or for scholarly context; use standard exam references only to cross-check, never as the sole source.

Do not rely on memory alone for exact dates, office-holders, election results, legal provisions, treaty terms, disputed boundaries, casualty figures, statistics or contested interpretations. When sources differ, identify the difference and explain which is best supported and why; distinguish official versions, estimates and later scholarship. For a superseded law or status, verify its historical version and label it accordingly. Record verified links and an access date if the source is time-sensitive or a current-status claim.

## Previous Year Questions (PYQs)

After completing the main content, search for UPSC Civil Services (Prelims and Mains) PYQs directly relevant to today's topics. Include related State PSC questions only if clearly labelled and relevant; do not substitute them for UPSC questions without saying so.

- Use web/research tools to find authentic PYQs from official UPSC papers or reputable compilations. Relevant Mains questions may come from GS Paper I (post-independence consolidation), GS Paper II (polity, governance, international relations) or GS Paper III (economy, security) when directly related; label the paper accurately. Do not add generic or loosely related questions.
- For each PYQ provide: year and paper (for example, `UPSC CSE Prelims 2019`); full question text; all options for Prelims MCQs; the correct answer clearly marked; a brief explanation linked to the relevant section of the notes; and a link to the verifying source. For Mains, give a short **suggested answer approach [Additional]**, explicitly described as study guidance, not an official marking scheme.
- If no authentic PYQ can be verified for a subtopic, state **[No verified PYQ found for this topic]** and list those subtopics. Never invent a question or present a mock question as a PYQ.
- Group questions under a dedicated `<h2>` titled **Previous Year Questions (PYQs)**. Aim for 3-8 questions depending on topic breadth; fewer are acceptable when only a few can be verified.

## Mandatory Ending Sections

End the HTML document with all of these sections, in this order:

1. **Key Facts for Prelims**
2. **Mains Points**
3. **Timeline for Quick Revision** (each entry links to its relevant section or figure ID)
4. **Personalities, Institutions and Terms** (one-line identification of each important name, institution, party, organisation, law, accord or term introduced in the notes)
5. **Common Traps / Confusions**
6. **30-Second Revision**
7. **Previous Year Questions (PYQs)**
8. **Corrections Made** (one link per correction ID)
9. **Visual Representations Required / Recommended** (list every included map, timeline and figure; link every marker; if nothing required remains, state **[All necessary visual representations included]**)
10. **Open Sources / Further Reading** (descriptive, clickable HTTPS links; prefer direct official, archival or NCERT pages over home pages; never guess a URL - verify it or use a verified landing page)

## Quality Checks

After creating the file:

- Validate that core HTML tags are balanced and run editor diagnostics; fix relevant errors.
- Confirm the title, visible heading and filename consistently use today's date, and that the file is in the current workspace.
- Confirm `[Correction]`, `[Additional]` and every mandatory ending section are present. If there are no substantive corrections or relevant additions, state that explicitly rather than inventing them. Every correction ID must be linked from **Corrections Made**.
- Confirm important events have dates or explicitly stated approximate/disputed periods; check dates, tenures, election years and legal milestones for consistency across notes, tables and timelines.
- Confirm every substantively mentioned area, state, city, battlefield, border, country or other mapped feature has a map or a precise marker beside its first substantial mention. Check boundary labels, historical names and disputed lines carefully.
- Open the generated HTML in a browser and visually check every SVG map and timeline for overlapping labels, misplaced features, incorrect sides of coastlines or borders, and screen/print legibility; fix issues.
- Search for misspelt names, wrong dates, mixed-up persons or institutions, incorrect Articles or Amendments, and unsupported statistics or causal claims identified during research. Check for stale current-status claims and clearly identify any remaining **[Verification Required]** items.
- Do not alter unrelated files or earlier daily notes.

In the final response, provide a clickable link to the created file and briefly state what was verified, the maps/timelines/visuals included, and any items left as **[Verification Required]**. Keep the response concise.
