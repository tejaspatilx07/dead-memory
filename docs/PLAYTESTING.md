# Playtesting and release checklist

Use this for **independent testing** of the [public V5.2 build](https://dead-memory-64k.tejasdrive07.chatgpt.site/).

## Blind first-play procedure

Give a first-time player only the game URL. Do **not** explain the deletion system, Pip, echoes, puzzles or endings before play.

Ask them to record:

1. What did they think the goal was after the opening?
2. When did they first understand what deletion did?
3. Did they understand the choice between Pip and the second jump?
4. Did their recorded self's capabilities surprise them?
5. Was the Purge exciting, frustrating or unclear?
6. Did they feel that more than one solution was possible?
7. Where did they use a hint, fail repeatedly, or stop?
8. Did the experience motivate a second playthrough?
9. Which single moment do they remember afterward?

## Devices and accessibility

- [ ] Windows desktop browser + keyboard
- [ ] macOS or Linux browser if available
- [ ] Physical Android phone (portrait and landscape)
- [ ] Physical iPhone (portrait and landscape)
- [ ] Sound muted / sound enabled
- [ ] Reduced motion setting
- [ ] Mouse, keyboard, touch and simultaneous touch inputs
- [ ] Browser tab switching and auto-pause
- [ ] Refresh and Continue / save persistence
- [ ] Narrow-screen overlay and text visibility

## Mechanical regression

- [ ] Story, Corrupted and Zero Loss all launch
- [ ] First sacrifice yields two viable routes
- [ ] Echo preserves the capabilities it had at recording time
- [ ] Different deletion strategies solve the same obstruction
- [ ] Rook attack warnings and consequences are readable
- [ ] Purge chase has a reachable escape route
- [ ] Purge's resource decision clearly explains the trade-off
- [ ] Hints do not automatically spoil later puzzles
- [ ] Falling does not require replaying already-solved unrelated puzzles
- [ ] Zero Loss secret route is reachable
- [ ] Endings and subsequent Archive progression save correctly
- [ ] No blocking collision, softlock, invisible objective or corrupt save
- [ ] Actual mobile performance is acceptable

## Documentation and competition checks

- [ ] Public unsigned-in access works from a fresh browser
- [ ] Trailer URL loads without login
- [ ] All claimed features match the published release
- [ ] No personally identifying or sensitive data in game or repository
- [ ] Confirm the current competition requirements on the official site
- [ ] Keep submission separate from publishing a public repository

## Evidence

Retain test date, browser/device, specific route, expected and actual behaviour and a short reproduction sequence for each issue. An automated route simulation is useful but **does not replace human gameplay testing**.
