# Hamilton Family Christmas

The countdown display for the living room TV: https://quan490-stack.github.io/hamilton-christmas/

## Change what the TV shows (from your phone)

Edit **family.json** (tap the file, then the pencil icon, then **Commit changes**). The TV picks it up within about 10 minutes.

- **messages**: notes for the Family Board. Several messages take turns every 20 seconds.
- **niceList**: names on Santa's Nice List.
- **events**: extra countdowns for after New Year's, such as birthdays. Use the month and day as `MM-DD`:

```json
"events": [
  { "name": "Kylan's birthday", "date": "03-14", "happy": "Happy Birthday, Kylan!" },
  { "name": "our beach trip", "date": "07-02" }
]
```

Keep the quotes, commas and brackets exactly like the example, or the TV keeps the last version that worked.

## Remote

OK: summon Santa · ◀ ▶: change scene · ▲: music · ▼: catch-the-presents game · 7: trivia · 3: "I found the elf!" · 9: fireworks
