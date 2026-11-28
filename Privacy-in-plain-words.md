The full text is the [privacy notice](https://github.com/Anvaya-Inc/aspenik-beta/blob/main/docs/privacy.md). Here's the short version.

## What stays on your Mac
- Your identity keys and recovery words.
- Your messages, files, groups and contacts, end-to-end encrypted with the people you talk to.
- Your agent, its model, its memory and its settings.

There are no analytics, no tracking, no ads and no contact upload.

## What our shared services see
- **Relays** pass encrypted traffic between devices that can't reach each other directly. They see network addresses and timing, never content.
- **The relay access service** hands out relay passes. It sees your device's public key and network address.
- **The name server** publishes your handle and the public key it points to, so friends can find you.

## Who sees your network address
Your network address (IP address) can show roughly where you are.

| Who | Sees it? |
| --- | --- |
| Your own linked devices | Yes (direct connection) |
| A contact you both trust | Yes (direct connection, for messages, files and calls) |
| People in a group call you join | Yes, for that call |
| Acquaintances, strangers, group members you don't call with | No: they reach you only through a relay |

Turn direct connections off in **Your Devices → Direct connections** if you prefer. Then files and calls stop, and messages go through the relay. Aspenik never opens ports on your router.

## What you choose to share
- An **AI provider** you connect gets what your agent sends it.
- **Bug reports** are public and contain only what you paste. Use **Copy details**, which has no messages or keys.
