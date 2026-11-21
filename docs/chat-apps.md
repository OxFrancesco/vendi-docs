# Chat apps

Message Vendi from WhatsApp, Telegram, iMessage, Slack or Discord, and let it read your chats in Beeper.

On the site: https://ttfunnel.ai/docs/chat-apps

Link one in **Integrations › Messaging**.

- WhatsApp
- Telegram
- iMessage
- Slack
- Discord

## Link an app

- **WhatsApp and iMessage.** Enter your phone number, then send the message Vendi prepares from that phone.
- **Telegram.** Press **Connect**, then **Start** in the bot.
- **Slack.** Press **Connect** and approve the install. Commands start with `/vendi`, as in `/vendi help`.
- **Discord.** Press **Connect** and approve. Vendi only reads your direct messages.

## How it works

- Vendi works with all your apps here, like on the web.
- Approve changes with the buttons on each card, or a poll on WhatsApp. With one change waiting, "yes" or "no" works too.
- In Telegram, cards are drawn inside the chat. Several waiting changes share one card with a tick each, and an approved change keeps an Undo button. Vendi's questions, lead lists, pipeline numbers, free times and email drafts are cards too: tap an answer, open a lead to save it, or pick a time. This needs a recent Telegram app; an older one shows the card's title, and typing "approve" still works.
- Lead lists and automation results arrive here when they're ready.
- After a few quiet hours, the next message starts a new conversation. `/new` starts one now.
- Send `/help` for every [command](shortcuts.md#commands). Voice notes work too, see [Voice](voice.md).

## In a group

Add Vendi to a Telegram or WhatsApp group with `/groups`, then mention it or reply to one of its messages. Everyone asks with their own Vendi. To ask about someone's message, like "add this to our competitor list", reply to it and mention Vendi: it reads the message you replied to as what you mean.

iMessage groups need a dedicated line. The shared number assigned during normal setup only works in private chats. If you have a dedicated Vendi line, add it to your iMessage group, connect iMessage privately first, then start a message with "Vendi, ..." or reply to Vendi. Replies, files, typed approvals and group reminders work there. iMessage has no receipt reactions or interactive cards.

On the web, open an agent's settings and choose **Connect a group** to have an agent you created answer there with the memory and apps you allow. An iMessage group only appears after you've asked Vendi something in it on a dedicated line. Other people in the group still ask their own Vendi with their own access rules.

On Telegram, when Vendi is an admin of the group, an answer that asks you something, like which company you mean or which app to connect, shows to you alone, and the rest of the group doesn't see it. So does the line that tells someone who hasn't connected Vendi how to do it. Telegram may drop those if you're offline or restart the app. Mention Vendi again with your answer if the question is gone. When Vendi isn't an admin, these go to the group and say who they're for.

To catch up in a Telegram group, choose `/tldr` from the command menu. Vendi sums up the messages it saw there in the last day, up to the latest 40. Only you see the command and the summary, which Telegram may drop if you're offline or restart the app. It reads what the group wrote and nothing from your Vendi, and you need to have connected Telegram. You get one every two minutes in a group, and a group gets five an hour. If your Telegram app sends `/tldr` as a normal message, Vendi answers you alone only when it's an admin of the group.

Your calendar, meetings, email and memory stay out of the group; anything private comes to you in a direct message. A change you ask for, like a new Linear issue, waits for your approval in a direct message, never in the group, and what Vendi writes about it goes there too. If Vendi can't reach you there, the group gets one line asking you to message it and send `/changes`. Typing "approve" or "ok" in the group decides nothing. In the direct message, use the buttons or reply "approve" or "dismiss": a plain "ok" only decides a change you asked for in that direct message.

On Autopilot, changes that don't always ask for approval run at once, so there's no approval and Vendi's answer in the group can mention them. Files and photos sent before your question come with it.

Ask for something on a schedule and it posts there, like "every Monday, post a summary of our Renewals page here". These automations read the team's notes, the team's CRM and workspace apps and the web. They don't see what's said in the group, never change records, can't run after a meeting, and post nothing when nothing changed. Vendi tells you privately when you set one up, and whoever is in the group reads every post, including anyone who joins later. They're yours, so you pause or delete them on **Automations**, or by asking in the group. On Telegram and dedicated-line iMessage, one pauses itself if you leave the group, and on any app if Vendi can't post there.

Reminders work from a group too. "Remind me tomorrow at 9 about the contract" reaches you in a direct message, and the group only sees that it's set. "Remind Giorgio on Friday to send the deck" posts in the group on Friday, addressed to Giorgio.

## Beeper

Beeper is different: you don't message Vendi there. Vendi reads your own chats in Beeper, like WhatsApp, Signal, LinkedIn and Instagram, so it can answer from them and leave you drafts.

- Ask Vendi: "What did I miss on WhatsApp today? Who's waiting for an answer from me?"
- Ask Vendi: "Find what [name] said about pricing in my chats, and draft a reply I can send."

- It works only while your computer is on with the TTFunnel desktop app and Beeper Desktop open. Connect it in the desktop app, under **Integrations › Messaging**.
- Vendi only reads. It never sends, edits or deletes a message. A draft in Beeper's message box, archiving a chat and reminders wait for your approval like any change, and a draft with a file always does.
- Beeper connects to WhatsApp as a linked device, under Beeper's own terms.

Note: Coming soon: Vendi following your customer groups and finding what needs doing. See [Group chats](group-chats.md).
