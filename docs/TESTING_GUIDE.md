
# Guardian — Testing Guide

## Environment

- Flutter SDK.
- Android Studio.
- Android test device.
- Firebase test project.
- Team-controlled test contact.

## Test Cases

| Test | Expected Result |
|---|---|
| Application startup | Application opens successfully |
| Permission handling | Required permissions are requested |
| Sensor monitoring | Accelerometer readings are received |
| High-impact trigger | Confirmation countdown appears |
| Countdown cancellation | Alert is cancelled |
| Voice trigger | Configured keyword is recognized where supported |
| Location retrieval | Available GPS coordinates are returned |
| Firebase event logging | Event is stored when backend access is available |
| SMS attempt | Alert dispatch is attempted |
| Audio recording | Audio recording is created when permitted |
| Gemini integration | Incident summary is generated when configured |

## Testing Safety

- Use test contacts only.
- Never send test alerts to public emergency numbers.
- Do not stage actual accidents.
- Do not assume that an SMS attempt guarantees delivery.
- Record device model and Android version during testing.

## Evaluation

Document the results of each test, including:

- Device information.
- Permissions granted.
- Network availability.
- Expected behavior.
- Actual behavior.
- Known limitations.
