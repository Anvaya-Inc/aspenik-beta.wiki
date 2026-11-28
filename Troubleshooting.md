## The install command fails or macOS blocks the app
- Check you're on Apple silicon with macOS 14 or later.
- Run the command again. It downloads over HTTPS and checks the file before replacing the app.
- If macOS says the app can't be opened, go to **System Settings → Privacy & Security** and choose **Open Anyway**.

## My friend can't find me
- Send them your handle (You → Handle) or an invite (People → Invite).
- Your Mac needs to be awake with Aspenik running when they knock.

## A message says "Unreachable" or is stuck
- It's waiting on your Mac until theirs is reachable. It goes as soon as they're back, if your Mac is still awake with Aspenik running.
- If they have an **anchor**, it shows "Mailbox": the anchor holds it for them.

## Files or calls aren't available
- You both need to mark each other **Trusted**. The chat header says "Waiting for … to trust you back" until they do.
- You need a direct connection. The chat header says "Direct connection" when it's ready. If it doesn't appear after a minute:
  - check **Your Devices → Direct connections** is on, on both Macs;
  - try another network. Some offices, hotels and phone hotspots block direct connections;
  - restart Aspenik on both Macs.

## No sound or camera in a call
Allow Aspenik in **System Settings → Privacy & Security → Microphone** and **Camera**, then call again.

## The agent is slow or won't start
- Check **Your Devices → Agent runtime**. Close big apps, or connect an AI provider instead.
- Smaller Macs may run only smaller models.

## Something else
Open **Your Devices → Health → Copy details** and paste it into a [bug report](https://github.com/Anvaya-Inc/aspenik-beta/issues/new?template=bug.yml). It contains no messages or keys.
