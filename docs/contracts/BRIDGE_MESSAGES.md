# Bridge Message Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** ADR-001, ADR-008, Part 3 §7.8

The Bridge is the only communication path between the Python Strategy Runtime and the MQL5 Execution EA.
No other bridge messages may be introduced without a new approved ADR.

---

## Python → Bridge (Commands)

| Message | Description |
|---------|-------------|
| START_RUNTIME | Instruct the EA to begin accepting commands. |
| STOP_RUNTIME | Instruct the EA to stop accepting new commands. |
| SUBMIT_ORDER | Submit a new market or pending order. |
| MODIFY_ORDER | Modify SL / TP / price of an existing order. |
| CLOSE_POSITION | Close an open position. |
| SYNC_STATE | Request full state synchronization. |
| PING | Health check / latency probe. |

---

## Bridge → Python (Events / Acknowledgements)

| Message | Description |
|---------|-------------|
| ACK | Generic acknowledgement of a received command. |
| HEARTBEAT | Periodic health signal from the EA. |
| ORDER_ACCEPTED | Broker accepted the order. |
| ORDER_REJECTED | Broker rejected the order. |
| POSITION_UPDATE | Position state changed (partial fill, modification, etc.). |
| POSITION_CLOSED | Position was fully closed. |
| ERROR | Bridge or EA reported an error. |

---

## Common Message Envelope

Every bridge message shall contain at minimum:

- message_type
- message_id (UUID)
- correlation_id (UUID)
- timestamp (ISO-8601)
- payload

---

## Freeze Rule

These message types are now part of the V3 public contract.
Any addition or rename requires a new approved ADR.
