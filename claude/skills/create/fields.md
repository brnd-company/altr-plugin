# Targets and fields of edit_work

`changes` is a list of `{ target, id, value }`. Only the fields in `value` change. A new character needs name, persona, speech and greeting. Use null to clear a field and `action: "delete"` to remove an item. A list field is replaced as a whole.

| target | id | fields |
|---|---|---|
| `work` | | name, tagline, tags, genres (one or two of simulation, romance, gl, roleplay, scifiFantasy, rofan, sliceOfLife, martialArts, period, bl, fanfic, utility, other), rating (all or 15), language, creator, audience (men, women, general), player { name (who the reader plays, 60 characters), about (160 characters), examples [{ title, about }] (up to 3) } |
| `about` | | text (introduction, Markdown) |
| `detail` | | text (detail page, HTML) |
| `character` | lowercase letters, digits, hyphens | name, role, age (a whole number from 19 to 120; for someone centuries old, the age they look), persona, speech, greeting, scenario, greetingLabel, greetingGuide { now (160 characters), choices [three things to do first, 60 characters each] }, alternateGreetings [{ label, text, guide }], examples [{ user, character }], anchors [facts that do not change], intro, profile { nature, desire, wound, secret, rules }, relations { other character id: one line } |
| `episode` (story) | | title, goal, advanceWhen (20 characters or more), body, choice (the line that leads into this episode), hook, sceneId (the scene of this episode, whose background it uses), endings [{ id, label, text }] |
| `scene` (story) | | title, header (place and time), cast [character ids], next [scene ids], mood, weather |
| `variable` (story) | | label, initial, min, max, rule |
| `lore` | | keys, content |
| `image` | its label | when (the moment it belongs to). The file is filled in when the picture is added |
| `story` | | opening, relations [{ id, label, from, to, initial, min, max, maxStep }], bonds [{ a, b, label }], items [{ id, name, description }], roles [{ id, name, description }], places, factions, timeline, flags |

## Example

```json
[
 { "target": "character", "id": "mara", "value": {
   "name": "Mara Quill", "role": "Night pharmacist", "age": 29,
   "persona": "Night pharmacist who learns the names of people who cannot sleep.\nOutside: few words, quick with numbers.\nOnly for you: leaves the light on after closing, writes a few words on the back of your receipt.\nWhat you hold: you know the shop is for sale. She knows you buy the same medicine every month.\nWants today: to answer the buyer before morning.",
   "speech": "Short sentences. \"You again.\" \"Sit. Don't hover.\" Mutters the names of medicines when she is flustered.",
   "greeting": "\"We're closed.\" Mara says it, but her hand has left the shutter. A sales contract lies open on the counter. \"You saw that. Are you going to forget it, or ask?\"",
   "examples": [{ "user": "What's the contract?", "character": "\"Paper.\" Mara turns it over. \"You'll get your usual. Don't ask about that.\"" }] } },
 { "target": "episode", "id": "ep-2", "value": {
   "title": "A customer in the rain", "goal": "You learn why Mara is selling the shop.",
   "advanceWhen": "You read the name on the contract aloud in front of Mara.",
   "choice": "That name on the contract. It's your brother's, isn't it?" } }
]
```
