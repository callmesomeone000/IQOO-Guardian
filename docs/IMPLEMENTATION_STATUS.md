
# Guardian — Implementation Status

## Implemented Components

| Component | Technology | Purpose |
|---|---|---|
| Mobile application | Flutter | User interface and application logic |
| Impact detection | sensors_plus | Accelerometer-based event detection |
| Voice monitoring | speech_to_text | Recognition of emergency keywords |
| Location tracking | Geolocator | GPS and last-known location |
| Emergency database | Firebase Firestore | Emergency event storage |
| Audio recording | record | Capturing emergency audio |
| Cloud storage | Firebase Storage | Storing recorded audio |
| AI incident analysis | Gemini API | Generating contextual incident summaries |
| Emergency communication | SMS | Notifying trusted contacts |
| Background monitoring | Flutter Background Service | Background monitoring functionality |

## Components Requiring Further Development

The following capabilities are not operational in the supplied source snapshot:

- Offline Whisper speech recognition.
- YAMNet audio-event classification.
- GPS and PDR sensor fusion.
- Bluetooth and Wi-Fi Direct emergency relay.
- Verified nearby medical-centre integration.

These features must be implemented and tested before being described as completed capabilities.

## Current Scope

The current proof of concept focuses on:

1. Detecting potential emergencies using smartphone motion.
2. Recognizing configured emergency voice keywords.
3. Retrieving available GPS coordinates.
4. Preparing emergency alerts.
5. Attempting to notify trusted contacts.
6. Recording and storing emergency audio.
7. Providing optional AI-assisted incident summaries.

## Limitations

Guardian is an experimental proof of concept.

Detection accuracy, GPS availability, background execution and message delivery depend on device hardware, permissions, operating-system restrictions and network availability.
