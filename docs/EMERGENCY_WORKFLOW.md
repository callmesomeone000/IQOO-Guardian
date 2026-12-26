
# Guardian — Emergency Workflow

## Main Pipeline

DETECT → UNDERSTAND → VERIFY → LOCATE → RESPOND → RELAY

### 1. DETECT

The application monitors available smartphone signals.

Potential emergency indicators include:

- Sudden acceleration changes.
- Unusual motion patterns.
- Configured emergency voice keywords.

### 2. UNDERSTAND

Available speech and AI services help interpret emergency context.

The intended extended pipeline includes:

- YAMNet for sound-event classification.
- Whisper for speech transcription.
- Gemini for contextual interpretation.

The offline YAMNet and Whisper components require model assets and inference integration before they can be demonstrated as working.

### 3. VERIFY

A confirmation mechanism can help distinguish accidental triggers from possible emergencies.

A countdown can allow a user to cancel an alert when appropriate.

### 4. LOCATE

The application attempts to retrieve available location information through GPS.

PDR-based location continuity is a planned extension, not an implemented capability in this source snapshot.

### 5. RESPOND

Guardian prepares an emergency message containing available information:

- Emergency status.
- Available location.
- Incident summary.
- Trusted contact information.

### 6. RELAY

The current implementation attempts communication through available services, including SMS.

Bluetooth and Wi-Fi Direct peer-to-peer relay are planned extensions and must not be represented as working until implemented and tested.
