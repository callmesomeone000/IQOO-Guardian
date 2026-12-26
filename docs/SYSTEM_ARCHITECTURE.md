
# Guardian — System Architecture

## Overview

Guardian is designed as a smartphone-based emergency detection and response system.

It combines sensor monitoring, voice recognition, location services, cloud infrastructure and emergency communication.

## Architecture

```mermaid
flowchart TD
    A[Smartphone Sensors] --> B[Emergency Detection]
    C[Microphone] --> D[Voice Recognition]

    B --> E[Emergency Understanding]
    D --> E

    E --> F[Incident Verification]

    F --> G[Location Retrieval]

    G --> H[Emergency Response]

    H --> I[Firebase]
    H --> J[SMS Alerts]
    H --> K[Audio Evidence]

    I --> L[Trusted Contacts]
    J --> L
    K --> I
```

## Main Modules

### 1. Detection Module
Monitors smartphone motion and identifies possible impact events.

### 2. Voice Recognition Module
Uses device speech recognition to identify configured emergency keywords.

### 3. Incident Understanding Module
Uses available AI services to generate a concise emergency summary.

### 4. Location Module
Retrieves current or last-known GPS coordinates.

### 5. Emergency Response Module
Prepares alerts and attempts to notify configured contacts.

### 6. Cloud Infrastructure
Uses Firebase for authentication, event storage and audio storage.

## Future Architecture Extensions

- GPS and PDR sensor fusion.
- Offline audio-event classification.
- Offline speech recognition.
- Bluetooth and Wi-Fi Direct peer relay.
- Responder and medical-centre integration.
