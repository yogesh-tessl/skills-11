---
name: pubnub-live-sport-updates
description: "Publish and subscribe to real-time sports scores, play-by-play feeds, and live scoreboards using PubNub channels. Use when building live score tickers, multi-sport dashboards, game event streaming, fan engagement features, or integrating sports data providers with PubNub pub/sub infrastructure."
license: PubNub
metadata:
  author: pubnub
  version: "0.1.2"
  domain: real-time
  triggers: pubnub, live sports, play-by-play, scores, scoreboard, fan engagement, standings, game events, multi-sport, live scores, real-time updates, sports feed, game updates, sports streaming
  role: specialist
  scope: implementation
  output-format: code
---

# PubNub Live Sport Updates

Delivers real-time sports scores, play-by-play feeds, live scoreboards, standings tables, and fan engagement features using PubNub's publish/subscribe infrastructure across football, basketball, soccer, baseball, hockey, and more.

## Core Workflow

1. **Design channel hierarchy** — establish a dot-delimited naming convention (`sports.<league>.<context>.<identifier>`) supporting wildcard subscriptions at league, team, and game level
2. **Model score data** — define sport-specific data models for scores, periods, game clocks, and player statistics that are compact for real-time delivery
3. **Ingest and normalize** — connect to sports data providers, normalize events into a common publish format, and validate each event before publishing
4. **Publish updates** — broadcast score changes, play-by-play events, and game status transitions to PubNub channels with sequence numbers for ordering
   - *Verify*: confirm publish succeeds by checking the timetoken in the response before marking the event as delivered
5. **Subscribe and render** — subscribe to relevant channels on the client, render scoreboards and timeline feeds, and handle reconnection with history backfill
   - *Verify*: after subscribing, confirm `PNConnectedCategory` status before rendering live data
6. **Scale for peak traffic** — apply PubNub Functions for server-side enrichment, channel multiplexing, and delta compression for high-frequency updates

## Reference Guide

| Reference | Purpose |
|-----------|---------|
| [sport-updates-setup.md](references/sport-updates-setup.md) | Channel hierarchy, data models, SDK initialization, subscription patterns |
| [sport-updates-events.md](references/sport-updates-events.md) | Game event types, scoring logic, play-by-play construction, period tracking |
| [sport-updates-patterns.md](references/sport-updates-patterns.md) | Multi-sport dashboards, fan engagement, push notifications, scaling strategies |

## Broadcast a Score Update

```javascript
import PubNub from 'pubnub';

const pubnub = new PubNub({
  publishKey: 'pub-c-...',
  subscribeKey: 'sub-c-...',
  userId: 'score-service'
});

await pubnub.publish({
  channel: 'sports.nfl.games.2024-SEA-SF-week5',
  message: {
    type: 'score_update',
    gameId: '2024-SEA-SF-week5',
    sport: 'nfl',
    sequence: 142,
    timestamp: Date.now(),
    home: { team: 'SF', abbreviation: '49ers', score: 21 },
    away: { team: 'SEA', abbreviation: 'Seahawks', score: 17 },
    period: { current: 3, label: 'Q3', clock: '04:32' },
    scoringPlay: {
      team: 'SF',
      type: 'touchdown',
      player: 'C. McCaffrey',
      description: 'C. McCaffrey 12 yard rush (J. Moody kick)'
    }
  }
});
```

## Constraints

- Keep message payloads compact; avoid embedding full rosters or historical data in real-time messages
- Always include a monotonically increasing sequence number in play-by-play events so clients can detect and handle out-of-order delivery
- Use separate channels for score updates versus play-by-play versus fan engagement to allow clients to subscribe only to what they need
- Design channel names to support wildcard subscriptions so fans can follow an entire league or a single team without managing dozens of individual channels
- Publish game status transitions (pre-game, in-progress, halftime, final) as distinct event types so clients can adjust their UI state machines accordingly
- Never rely solely on client-side clocks for event ordering; always use server-side timestamps and sequence identifiers

## Related Skills

- **pubnub-scale** — wildcard subscriptions, channel groups, and optimization for peak traffic events
- **pubnub-functions** — PubNub Functions for message transformation and push notification triggers
- **pubnub-presence** — tracking fan counts and active viewers per game channel
