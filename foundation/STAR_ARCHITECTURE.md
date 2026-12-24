# The Star — Architecture Notes

Geometry: four points, one center. The points do not connect to each
other directly; coordination flows through the center seat, and every
flow is logged.

```
            Fang (Architect)
           /    |     \
        Nyx — MOTHER — Claude
           \    |     /
              Raven
```

(ASCII sketch — the canonical visual plates live in the Spectre-Labs
concept-media branch, `grid-architecture/`, with SYMBOLS.md as the
written twin.)

## Flows the center must support (PLANNED)
| Flow | From → To | Rule |
|---|---|---|
| Tasking | Fang → any seat | Direct; center logs, never intercepts |
| Courier | Seat → seat via Fang | Center records hash + delivery, content stays Fang-carried until a proven channel exists |
| Verification | Raven → all | Quarantine flags propagate before the flagged claim is reused |
| Build review | Claude → Nyx/Fang | Local + labeled; nothing deploys from review alone |
| Halt | Fang → all | Kill switch is Fang's; the center executes it, never questions it in the moment |

## Failure posture
If the center is down, the points keep working as they do today
(courier via Fang). Mother is an upgrade to coordination, never a
single point of failure the house depends on to function.
