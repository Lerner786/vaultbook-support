# Vaultbook Support

Vaultbook is a private, encrypted journal. Your entries are stored only on your device, and only you can read them.

## Contact

Questions, bug reports or feedback: **hamydrezayi@gmail.com**

I usually reply within 2 business days. If you're reporting a bug, please include your device model and iOS version.

## FAQ

**I forgot my password. Can you recover my journal?**
No. Your journal is encrypted on your device with your password. Nobody, including the developer, can read or recover it without that password.

**Is my journal stored in the cloud?**
No. Vaultbook has no accounts and no servers. Everything you write or add stays on your device. If you export your journal, the file is saved wherever you choose.

**What does Vaultbook send over the internet?**
Your entries are never sent anywhere. If you add a place or the weather to an entry, your location is sent to Apple's services (Apple Maps and WeatherKit) to look up the place name and current weather. You can turn Maps and Weather off in Vaultbook's Settings.

**How is my journal protected?**
Entries, photos, audio, places and moods are encrypted with AES-256-GCM. Keys are exchanged with a hybrid post-quantum scheme (ML-KEM-1024 + X25519), and your password key is derived with PBKDF2-SHA512. You can also lock the journal with Face ID.

**How do I delete everything?**
Open Settings in Vaultbook and choose **Erase Journal**. Deleting the app also deletes your journal.

## Privacy Policy

Read the full privacy policy: https://lerner786.github.io/vaultbook-privacy/
