## What you need
| | |
| --- | --- |
| Mac | Apple silicon (M1 or later), macOS 14 Sonoma or later |
| For the agent on your Mac | 16 GB of memory or more recommended. With less, connect an AI provider, or skip the agent. |
| A friend | Aspenik is a network: it's empty until someone you know joins. Start together. |

## Install or update
In Terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/Anvaya-Inc/aspenik-beta/main/install.sh | bash
```

Run the same command to update, or use **You → About & help → Check for updates**. The beta isn't notarised by Apple yet, which is why it installs with a script.

## First run
1. **Agree to the terms.**
2. **Create your identity.** Aspenik shows **24 recovery words**. Print them or save them as a PDF kept offline. They're the only way back if you lose this Mac and have no other linked device. Nobody, including us, can recover them.
3. **Check two of the words** to show you saved them.
4. **Stay reachable:** Aspenik opens at login and stays in the menu bar. Allow notifications.
5. **Pick a handle**, like `sunny-crane-52.aspenik.id`, so friends can find you.
6. **Your agent (optional):** Aspenik checks what your Mac can run. You can skip it; Aspenik works fully as a messenger.
7. **Invite a friend.** The invite message includes the install command.

Haven (the first item in the sidebar) then shows a **Getting started** list.

## Keep one Mac running if you can
Messages are delivered while the receiver's Mac is awake and Aspenik is running. If someone in your circle has a Mac that's often on, they can make it an **anchor** (Your Devices → Devices → "This Mac is my anchor"). It holds messages for their other devices while those are asleep.

## Uninstall
```bash
curl -fsSL https://raw.githubusercontent.com/Anvaya-Inc/aspenik-beta/main/uninstall.sh | bash
```
It asks before deleting anything, and removes the app **and everything Aspenik keeps on this Mac**. Your recovery words bring your identity back on any Mac.
