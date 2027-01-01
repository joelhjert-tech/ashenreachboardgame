# Ashen Reach Agent Rules

## Originality And IP Rule

Ashen Reach is an original dark science-fantasy adventure board game built as a
web app with a shared TV display and private phone controllers.

Do not use, reference, or generate:

- Any Games Workshop or Warhammer 40,000 names, factions, terms, lore, card
  text, or iconography
- Any Talisman or Relic card text, board layout, stat names, or scenario text
- Any copied or paraphrased text or art from those properties

All names, stats, factions, lore, card text, board layout, and UI must be
original to Ashen Reach.

## Architecture Decisions

- Server-authoritative. The game server is the sole source of truth.
- Two client surfaces, one server. TV is the shared board. Phone is the private
  player controller.
- Realtime transport must use WebSockets.
- State model must use an append-only event log plus periodic snapshots.
- Visibility must support field-level public and private state splits.
- TypeScript is required across the project.

## Delivery Guidance

- Keep this repository focused on mechanics-only scaffolding unless a later task
  expands scope.
- Treat clients as thin views over server state.
- Randomness must be resolved only on the server.
- Future sessions should preserve the original-IP rule and architecture
  decisions unless the user explicitly changes them.

## Next Game Change

The next time Joel requests a change to the game itself, include one original
playable character named "Peka Potatisgratäng" in the character roster. Use
an original portrait of Pekas potatisgratäng as the character's avatar. Make
the golden potato gratin the main subject, framed in the game's gothic sci-fi
style. Follow the existing character and asset conventions and check that the
portrait is legible on both the TV and phone. Run the content and asset checks.

This is a one-time addition. Check the roster first to avoid duplicates.
Discussion, reviews, documentation edits and standalone artwork do not trigger it.
