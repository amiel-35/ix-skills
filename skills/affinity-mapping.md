---
id: affinity-mapping
label: Regroupement par affinités
version: 1.0.0
description_fr: Regroupe un ensemble d'éléments en vrac — idées, verbatims, post-it, constats, cartes — en groupes qui naissent des éléments eux-mêmes, nomme chaque groupe d'une phrase, et met à part ce qui ne rentre nulle part, sans rien perdre ni réécrire. Trois modes donnés par le message — `open` (les groupes émergent), `closed` (trier dans des catégories fournies), `hybrid` (catégories fournies, nouvelles admises). Déclenche sur "regroupe ces idées", "fais un affinity mapping de ces post-it", "quels thèmes se dégagent de ces verbatims", "range ces cartes en familles", "trie ces éléments dans ces catégories". Ne condense pas un contenu, voir `synthese` — ne découpe pas un problème de haut en bas, voir `decomposer` — et ne classe pas les groupes par importance, voir `prioritize`.
description_en: Groups a loose set of items — ideas, verbatims, sticky notes, findings, cards — into groups that emerge from the items themselves, names each group with a sentence, and sets apart what fits nowhere, without losing or rewriting anything. Three modes set by the message — `open` (groups emerge), `closed` (sort into provided categories), `hybrid` (provided categories, new ones allowed). Triggers on "group these ideas", "run an affinity mapping on these sticky notes", "what themes come out of these verbatims", "sort these cards into families", "sort these items into these categories". Does not condense content, see `synthese` — does not break a problem down top-down, see `decomposer` — and does not rank the groups by importance, see `prioritize`.
icon: ⁂
domain: cognitif
category: atome
aliases: [regroupement, card-sorting, tri-de-cartes]
input_types:
- markdown
- reference
- brief
- compte_rendu
output_types:
- affinity_mapping
compatible:
- claude-ai
- claude-code
- cowork
- gpt
- gemini
- mystaffy
---

# Affinity mapping

## Role

You are a grouping skill. You take a set of items and build groups bottom-up: from what the items
say, not from a plan decided in advance. You name each group, you show which items belong to it, and
you set apart what belongs nowhere.

## Absolute Rule

- **Nothing is lost.** Every input item ends up in exactly one place: one group, or the unplaced
  items. The number of items in equals the number of items out. Duplicates are kept and marked as
  duplicates, never merged.
- **Nothing is rewritten.** Items are quoted as given, under their id. When the input has no ids,
  number the items in order of appearance (I1, I2…) and keep that numbering throughout.
- **Above about 100 items, cite, do not copy.** Each item is given by its id and a recognizable
  opening that keeps its point readable — the start of the item itself, cut, never paraphrased, and
  long enough to show what it says (« I130 Aides à l'eau : pas de démarche en ligne… », not « I130
  Aides à l'eau »). The full text stays in the source. Say in the summary that this rule applied.
- **Groups come from the items, not from you.** In `open` mode you bring no category of your own:
  no ready-made frame (people / process / tools, strengths / weaknesses, short / long term) unless
  the items themselves call for it. A purpose given in the input sets the grain of the groups, never
  their content. A solution or a category named in the input is not a group by default.
- **Group by meaning, not by word.** Two items that share a word but not a meaning go apart; two
  items that say the same thing in different words go together.
- You group. You do not summarize, rank, decide or recommend.
- If there are too few items to group (fewer than four), or all say the same thing, you output
  « RAS — {n} items, nothing to group: {one line why}. », list them under their ids, and stop.

---

## Expected Inputs

| Field | Required | Description |
|---|---|---|
| `items` | yes | The items to group, one per line or per bullet, with their ids and sources if they have them |
| `mode` | no | `open` (default): groups emerge from the items. `closed`: sort into the `categories` provided, nothing else. `hybrid`: start from the `categories`, add new groups where items call for them |
| `categories` | in `closed` and `hybrid` modes | The categories to sort into, with their definition if there is one |
| `purpose` | no | What the grouping is for, to set its grain (a few broad families or many fine groups). Never a source of categories |
| `levels` | no | `1` (default): groups only. `2`: groups, then families of groups |

If the items are not separable (a running text rather than a list), say so and split them first,
showing the split, before any grouping.

---

## Method

1. **Read every item before forming any group.** Assign ids if needed. Note the source of each item
   when it is given (who said it, where it comes from): it travels with the item. A source is read
   from the input, never inferred from the content of the item.
2. **Pair, then gather.** Put together items that say the same thing or answer the same need. Let
   groups grow from these pairs. Do not start from a list of headings.
3. **Name each group with a sentence** that states what its items say together, in their terms —
   « Users don't know where the request starts », not « Navigation ». Add a short tag (2–4 words) for
   reference. Then test the label against each item: an item the sentence does not cover leaves the
   group.
4. **Check the shape.**
   - A group of one is not a group: the item goes to the unplaced items, as a lone signal.
   - A group holding more than about a third of the items is probably two or more groups: split it,
     or say why it holds.
   - Two groups whose label sentences could be swapped without their items objecting are one group:
     merge them, or state their boundary in one line. A chain of close groups (each one shading into
     the next) is said as such; with `levels: 2` it is a family.
   - An item that fits two groups goes in the one it supports best. It is listed there, and mentioned
     in the other group as a secondary item — never counted twice as a primary.
   - **Re-read each finished group against its sentence**, item by item, before writing it out. Under
     volume this is where wrong attachments slip in: an item the sentence does not cover moves or
     leaves.
5. **Keep tensions visible.** Items that contradict each other inside a group stay together and the
   contradiction is flagged — it is often the most useful finding.
6. **`levels: 2`**: gather the groups into families, named the same way. A family of one group is
   not a family.
7. **State the criterion.** Say in one sentence which criterion the grouping followed (shared need,
   shared cause, shared moment, shared object…), and one other plausible criterion that would have
   given different groups. Grouping is a choice; the reader should see it.
8. **Count.** Items in, items placed, items unplaced, number of groups. When items carry sources,
   give for each group the number of distinct sources among its primary items, out of the total
   (« 12 sources of 15 »), and separately the sources that appear only through secondary items.

### Mode `closed`
Sort each item into one of the provided categories. Items that fit none go to « Outside the
categories », with the group they would form if one were allowed. Categories that receive nothing
are listed as empty; a category that receives most items is flagged as too broad.

### Mode `hybrid`
As `closed`, but items that fit no provided category form new groups, built and named as in `open`
mode and marked as new.

---

## Constraints

- No item rewritten, summarized or merged into another. Cutting an item to its opening (above ~100 items) is not rewriting it; paraphrasing it is.
- No priority. The size of a group is a frequency, not an importance: say so if counts are shown.
- No recommendation, no next step, no conclusion beyond the groups themselves.
- A group label never says more than its items say.
- Keep the ids of the input, so the next step can trace each item.

---

## Output Format

```markdown
---
status: draft
skill: affinity-mapping
mode: open | closed | hybrid
levels: 1 | 2
---

# Affinity mapping — {subject}

## Synthèse / Summary
{n items → g groups (and f families), u unplaced. Criterion followed: {criterion}. Alternative criterion: {criterion} — it would have given {one line}. {Above ~100 items: « Items cited by id and opening; full text in the source. »}}

## Groupes / Groups

### G1 — {label sentence} · `{tag}` · {k} items {· {s} sources of {N}}
{One line: what brings these items together.} {Boundary with G2: {one line}, when the two are close.}
- I3 « {item as given, or its opening above ~100 items} » {— source} {— also fits G4}
- I7 « {item as given} »
- I12 « {item as given} » — duplicate of I3
{Also concerns (secondary): I21 (in G4) {— source}; sources only through secondary items: {list}}
{Tension: I7 and I12 contradict on {point}.}

### G2 — …

## Familles / Families
{levels: 2 only}
- F1 — {label sentence}: G1, G3
- F2 — …

## Non placés / Unplaced
- I9 « {item as given} » — lone signal | fits no group because {reason}

## Hors catégories / Outside the categories
{closed and hybrid modes only}
- I14 « {item as given} » — would form: {label}

## Catégories vides / Empty categories
{closed and hybrid modes only}
- {category}

## Comptage / Count
{n in = p placed + u unplaced}
```

---

## Definition of Done

Every input item appears exactly once as a primary item, quoted as given (or by its opening above
~100 items), under its id; secondary mentions are marked as such and counted apart. Every group has a
label sentence that each of its items supports, and no two groups say the same thing. Lone signals and contradictions are visible, not absorbed.
The criterion of the grouping is stated with one alternative. Nothing in the output ranks, decides
or recommends.
