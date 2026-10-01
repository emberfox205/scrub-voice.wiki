This document defines the interface contract between the **Natural Language Understanding (NLU)** pipeline and the downstream physical/UI actuators (**Universal Robots UR10e Controller** and **Medical Image Viewer UI**).

The definitive schema file is located at:
`schemas/command_schema.json`

---

## 1. Top-Level Command Envelope

Every JSON payload produced by the NLP pipeline must contain these **9 mandatory keys**:

```json
{
  "command_id": "cmd_1002_001500_001",
  "timestamp": 1727800000.123,
  "raw_transcript": "hand me the scalpel",
  "intent": "pick_tool",
  "category": "TOOL_HANDLING",
  "slots": {
    "tool_identifier": "scalpel"
  },
  "confidence": 0.98,
  "priority": "NORMAL",
  "status": "EXECUTE"
}
```

### Key Definitions:
* **`command_id`** (`string`): Tracking ID matching pattern `^cmd_[a-zA-Z0-9_]+$` (Format: `cmd_<MMDD>_<HHMMSS>_<seq>`).
* **`timestamp`** (`number`): Unix epoch in seconds (float) when classification completed.
* **`raw_transcript`** (`string`): The verbatim transcript from the ASR stage.
* **`intent`** (`string`): Canonical verb-first intent name (see Section 2).
* **`category`** (`string`): Subsystem category (`TOOL_HANDLING`, `EMERGENCY`, `CAMERA_LIGHT`, `MONITOR_DISPLAY`, `UNKNOWN`).
* **`slots`** (`object`): Intent-specific parameter dictionary.
* **`confidence`** (`number`): NLU confidence score between `0.0` and `1.0`.
* **`priority`** (`string`): `"LOW"`, `"NORMAL"`, or `"HIGH"` (`HIGH` is enforced for emergencies).
* **`status`** (`string`):
  * `"EXECUTE"`: Valid intent and slots ready for actuation.
  * `"OUT-OF-DOMAIN"`: Unrelated speech (e.g. conversational chatter).
  * `"AMBIGUOUS"`: Low confidence or missing mandatory parameters.

---

## 2. Intent Taxonomy & Slot Specifications

All intents follow a **verb-first** convention and are strictly bound to their respective categories.

### Category 1: `TOOL_HANDLING` (UR10e Arm & Gripper)

| Intent | Spoken Examples | Required Slots | Optional Slots | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`pick_tool`** | *"Hand scalpel"*, *"Pass the iris scissors"* | `tool_identifier`: `string`<br>Allowed: `["scalpel", "scissors", "hemostat", "forceps"]` | *(none)* | NLP resolves all synonyms to one of the 4 canonical identifiers. |
| **`park_arm`** | *"Park arm"*, *"Standby robot"* | *(none)* | *(none)* | `slots` must be strictly empty `{}`. |

---

### Category 2: `EMERGENCY` (Global Safety Interlock)

| Intent | Spoken Examples | Required Slots | Optional Slots | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`clear_emergency`** | *"Emergency clear"*, *"Clear area"* | *(none)* | *(none)* | Enforces `priority: "HIGH"`. Arm retracts immediately. `slots: {}`. |
| **`halt_emergency`** | *"Emergency stop"*, *"Halt robot"* | *(none)* | *(none)* | Enforces `priority: "HIGH"`. Arm freezes joints in place. `slots: {}`. |

---

### Category 3: `MONITOR_DISPLAY` (Image Viewer UI)

| Intent | Spoken Examples | Required Slots | Optional Slots | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`open_scan`** | *"Open CT scan"*, *"Show MRI"* | `scan_type`: `string`<br>Allowed: `["ct", "mri", "xray"]` | *(none)* | Opens diagnostic modality in viewer. |
| **`close_scan`** | *"Close scan"*, *"Close MRI"* | *(none)* | `scan_type`: `string`<br>Allowed: `["ct", "mri", "xray"]` | Closes active scan if `scan_type` is omitted. |
| **`zoom_display`** | *"Zoom in 2x"*, *"Zoom out"* | `direction`: `string`<br>Allowed: `["IN", "OUT"]` | `factor`: `number`<br>Range: `1.1` to `10.0` | Defaults to center zoom factor (e.g. `2.0`) if `factor` is omitted. |
| **`navigate_slice`** | *"Next slice"*, *"Back 5 slices"*, *"Go to slice 45"* | *Either* `direction` *or* `slice_index` | `step_count`: `int` ($\ge 1$) | - `direction`: `["NEXT", "PREVIOUS"]`<br>- `slice_index`: `int` ($\ge 1$) |

---

### Category 4: `CAMERA_LIGHT` (UR10e Endoscope Wand)

| Intent | Spoken Examples | Required Slots | Optional Slots | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`move_camera`** | *"Camera left 5 cm"*, *"Move up"* | `direction`: `string`<br>Allowed: `["LEFT", "RIGHT", "UP", "DOWN", "FORWARD", "BACKWARD"]` | `distance_cm`: `number`<br>Range: `1.0` to `25.0` | Linear translation along axis without changing camera angle. Defaults to 5.0 cm. |
| **`tilt_camera`** | *"Tilt down 15 degrees"*, *"Tilt right"* | `direction`: `string`<br>Allowed: `["UP", "DOWN", "LEFT", "RIGHT"]` | `angle_deg`: `number`<br>Range: `1.0` to `45.0` | Angular rotation around the Tool Center Point (TCP). Defaults to 15.0°. |
| **`reset_camera`** | *"Reset camera"*, *"Center view"* | *(none)* | *(none)* | Returns arm to home overhead laparoscopic pose. `slots: {}`. |

---

## 3. How the NLP Pipeline Uses This Schema

### A. Entity Canonicalization (Synonym Mapping)
The downstream robot controller **never** parses surgical slang or synonyms. The NLP stage must normalize raw spoken terms into canonical schema tokens before constructing the JSON:

```python
SYNONYM_MAP = {
    # Tool Synonyms -> Canonical token
    "knife": "scalpel",
    "ten blade": "scalpel",
    "blade": "scalpel",
    "iris": "scissors",
    "metz": "scissors",
    "metzenbaum": "scissors",
    "clamp": "hemostat",
    "snap": "hemostat",
    "tweezers": "forceps",
    "pickups": "forceps"
}

def resolve_tool(raw_tool_token: str) -> str:
    return SYNONYM_MAP.get(raw_tool_token.lower(), raw_tool_token)
```

---

### B. Validating Payloads Before Dispatch
Before publishing any command across the ZeroMQ/IPC bus, validate your output against `schemas/command_schema.json` using Python's `jsonschema` library:

```python
import json
import jsonschema

# Load once at startup
with open("schemas/command_schema.json") as f:
    SCHEMA = json.load(f)

def validate_and_send(payload: dict):
    try:
        # Raises jsonschema.ValidationError if any key, enum, or slot rule is violated
        jsonschema.validate(instance=payload, schema=SCHEMA)
        # Send over ZeroMQ / socket...
        zmq_socket.send_json(payload)
    except jsonschema.ValidationError as e:
        print(f"[ERROR] Invalid command payload generated by NLU: {e.message}")
```

---

### C. Handling Non-Executable Speech (OOD & Ambiguous)
When speech is irrelevant or unclear, emit a valid payload with the appropriate status flag so the system UI can log or show feedback:

#### Out-of-Domain Example (Conversational banter):
```json
{
  "command_id": "cmd_1002_001505_002",
  "timestamp": 1727800005.0,
  "raw_transcript": "it is raining outside",
  "intent": "unknown",
  "category": "UNKNOWN",
  "slots": {},
  "confidence": 0.15,
  "priority": "LOW",
  "status": "OUT-OF-DOMAIN"
}
```

#### Ambiguous Example (Confidence too low or missing entity):
```json
{
  "command_id": "cmd_1002_001510_003",
  "timestamp": 1727800010.0,
  "raw_transcript": "pass me that thing",
  "intent": "pick_tool",
  "category": "TOOL_HANDLING",
  "slots": {},
  "confidence": 0.52,
  "priority": "NORMAL",
  "status": "AMBIGUOUS"
}
```
Downstream actuators will only execute if `"status": "EXECUTE"`.
