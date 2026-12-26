## Troubleshooting

### Flutter dependencies fail

Run:

flutter clean
flutter pub get

### Firebase initialization fails

- Verify Firebase configuration.
- Check the Android application ID.
- Verify that Firebase services are enabled.

### Gemini API errors

- Verify the API key.
- Check internet connectivity.
- Verify API access and quota.

### Location is unavailable

- Enable device location.
- Grant location permission.
- Test outdoors for better GPS reception.

### SMS is not sent

- Verify SMS permission.
- Use a device with cellular service.
- Check SIM availability and carrier restrictions.

### Background monitoring stops

- Check notification permission.
- Disable battery optimization for Guardian where supported.
- Verify foreground-service permissions.
