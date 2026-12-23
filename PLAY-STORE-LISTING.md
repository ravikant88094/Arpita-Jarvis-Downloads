# Google Play listing draft

## App name

ARPITA AI

## Short description

Hindi-English voice assistant for phone tasks, alarms, apps, and WhatsApp.

## Full description

Meet ARPITA AI, a Hindi-English voice assistant for everyday Android tasks.

FEATURES
- Ask for the current time or date.
- Open apps and phone settings.
- Set alarms and timers.
- Adjust media volume and control the flashlight.
- Prepare a call or WhatsApp message for you to review.
- On your explicit request, read visible messages in an open WhatsApp chat aloud using Android Accessibility.
- Choose an installed Hindi or English text-to-speech voice and select how ARPITA AI addresses you.
- Use common built-in conversational replies without an AI account or API key.

VOICE AND INTERNET
Speech recognition uses the recognition service installed on your Android device, which may need an internet connection and follows that provider's privacy terms. Built-in command handling does not require an AI API. Web search and opening WhatsApp features use those third-party apps and may use the internet.

PERMISSIONS
Microphone access is used for voice commands. Contacts access is requested only when you ask ARPITA AI to find a contact for a call or WhatsApp message. Accessibility access is optional and only used for the user-started feature that reads visible text in an open WhatsApp chat. ARPITA AI does not send messages automatically; you review and send them in WhatsApp.

Privacy policy: https://github.com/ravikant88094/Arpita-Jarvis-Downloads/blob/main/PRIVACY.md

## Suggested category

Productivity

## Console items still requiring developer input

- Choose the target countries, app availability, contact email, and whether the app is free or paid.
- Complete the content rating questionnaire and target-audience declarations truthfully.
- Complete Data safety from the final app behavior and Play Console's current form. Disclose that Android's installed speech-recognition provider may process audio; do not claim that speech recognition is necessarily on-device.
- Complete the Accessibility API declaration and provide a review video/instructions if Play Console requests them. Explain that access is optional and is only used after the user's explicit request to read visible WhatsApp chat text aloud.
- Upload Play Store screenshots, a 512x512 PNG icon, and a 1024x500 feature graphic.
- Upload a signed AAB. The CI AAB is unsigned unless the four upload-key GitHub Actions secrets are configured.
- Set up Play App Signing and follow the Play Console testing/review steps.

This draft is not a substitute for completing the Play Console declarations or Google's policy review.
