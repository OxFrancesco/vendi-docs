# Your own agents

An agent for a client or project, with its own memory, accounts and Telegram groups.

On the site: https://ttfunnel.ai/docs/custom-agents

Create an agent for a client or a project. It has its own chat, its own memory and, if you want, its own accounts in your apps. (Pro and Max)

## Create one

Press **+** next to **Agents** in the sidebar, give it a name and say what it's for. Its details open beside its chat. Creating agents is in early access, so the **+** shows only for teams that have it.

## Its memory

An agent keeps its own memory. Other agents can't read it, and it can't read theirs or your private notes in Company Info. See or edit it from **Details**, or in **Playbook › Memory**.

## Its apps

An agent only uses the accounts you give it. In **Details › Apps**, press **Connect** next to an app and sign in to the account you want it to use. From then on it uses only that account, for reading, changes and undo. If that sign-in stops working, the agent asks you to sign in again on a card in its chat, and Vendi tells you before handing it a job that needs it. **Disconnect** removes the account.

When an agent needs an app it has no account of, it stops and asks you in its own chat. One answer asks for one app at a time:

- **Allow** lets it use your account of that app for as long as you pick: **This answer**, **1 week**, **1 month**, **90 days**, **Until a date** or **Until I turn it off**. Anything longer than this answer goes on at once in the agent's chat, and its next questions use your account without asking until the time runs out. A change still follows your approval settings, with a card that says it uses your main account.
- **This answer** runs the question again with your account, in a chat of its own that opens when you press **Allow**. That chat starts with what was said before the question in the agent's chat, so "send it to him" still knows who and what. It covers that one answer and that one app, and the next question asks again. In that answer the agent reads, and a change still waits for your approval. It can't open web pages, run scripts, hand the job on, or write what it read to its memory, and **Update from chats** skips that chat.
- **Connect its own account** signs it in, and that lasts.
- **Not now** answers without the app. It works at once, even while the agent is still working, and holds until you write in that chat again.

When an automation asks, the card names the automation and starts at **90 days**. What you allow there is for that automation only: it runs again as soon as you press **Allow**, and its next runs need nobody, while the agent's own chats still ask. An automation that may make changes makes them without a card, as before.

When you ask Vendi to change something in an app that both you and one of your agents signed in to with their own account, Vendi first asks whose account it goes to, with one answer per account: **My Notion** and **Acme's Notion** for an agent called Acme. It doesn't ask when you already said, like "add it to my Notion" or "ask Acme to add it", when only one account has the app, in an agent's own chat, or for anything that only reads. In Telegram and WhatsApp the answers come as buttons, or as a numbered list where buttons aren't available. Picking the agent hands the job to it with everything it needs, so you don't repeat the details. If that chat already made changes in your own account of that app in the last day, Vendi offers to remove them there, and the removal waits for your approval like any other change.

Vendi can't read an agent's own accounts. When it looks something up in your account of an app that one of your agents also signed in to with its own account, like your calendar while the Acme agent has its own work calendar, it knows it read only yours. If your question names the agent, like "my meetings for Acme", or may be about that agent's work, Vendi asks the agent too and gives you one answer from both. If you name the agent's account, like "Acme's Notion", it asks only Acme.

**Details › Apps** lists what each agent may use: its own accounts, and yours with the date it ends. **Stop** ends one at once, and the agent asks again the next time it needs the app. **Connect** on an app it has nothing for lets it use your account for a week, a month, 90 days or until you turn it off, without waiting for it to ask. A team admin's limits still hold: an app they turned off for you stays off for your agents too.

A change through an agent's own account says so on its card too.

The same goes for your team's CRM, your team's email, Telegram groups and apps you connect through Executor. They have no separate account per agent, so **Allow** and **Not now** are the only choices. Gmail, Drive, Docs, Sheets, Outlook, Slack and Pipedrive work the same way for now.

Websites you've signed in to and Computer stay with Vendi. An agent can't use them.

## Lead lists

A lead list made in an agent's chat stays with that agent, even after you delete that chat. It isn't on your **Lead Gen** page or on company pages, and Vendi and other agents can't read it. Its link in the agent's chat opens it. To use it somewhere else, ask that agent, or have Vendi ask it.

## Calling other agents

Any agent can call Vendi to take on part of a job. Vendi works on that job with the agent's own accounts, the accounts of yours you allowed the agent to use, and its memory, and nothing more: if it needs another app, the agent asks you in its chat, the same way. That job counts as the agent's: an automation set up in it belongs to the agent, the agent's memory learns from it, and Vendi's doesn't. It calls other agents when you ask it to. Vendi can hand jobs to any agent, and knows which accounts each agent has of its own. What comes back is that agent's answer, and its memory stays with it. Calling an agent doesn't pass on your OK for a main account: the agent it calls asks for itself.

## Telegram groups

In **Details › Telegram groups**, press **Connect a group** and pick one. Vendi can't see your own Telegram, so a group shows up there once you've asked Vendi something in it. If yours isn't listed, **Add Vendi to a group** opens Telegram's picker: add Vendi, mention it in any message, and the group appears. In a group with topics, any topic works, and the whole group is one entry.

When you ask in that group, the agent answers there. Choose what it can share with the group, per group: its memory and each of its own accounts.

- A newly connected group starts with the agent's memory and its own accounts. An account you connect later starts off in groups you already connected. Your main accounts are never available in a group, even ones you allowed the agent to use.
- What's on goes straight in the group. What's off goes to your private chat, as in any group. That private answer comes from the same agent and only reads, because the question was written from what the group said. To change something, reply **do it** in that private chat and Vendi hands it to the agent, or ask in the agent's chat in Vendi.
- If a question needs an app the agent has no account of, it asks you in its own chat in Vendi, never in the group. Whatever you choose, the answer runs in a chat of its own in Vendi that only reads, with only your question in it, and it stays there.
- In a group and in its private answers, an agent can't open web pages, search the web or run scripts, and it can't connect apps or save files.
- A file sent to the agent stays with it, so it isn't saved to Company Info. To keep one there, send it to Vendi.
- It reads memory in the group but never changes it, and every change in an app waits for your approval, even with Autopilot on.
- "Remind me tomorrow to sign the contract" works in the group: the agent reminds you once, in your private chat with Vendi, and the reminder only reads. A repeating reminder, or one that posts in the group, is set up in the agent's chat in Vendi.
- Only your own questions reach your agent. A teammate who asks in the group gets their own Vendi. A client or anyone else who isn't on Vendi gets a short hint, and nothing of yours. There's no setting that changes this.

## Deleting an agent

**Delete** at the bottom of **Details** removes its chats, memory, automations, lead lists, email drafts, change history, app sign-ins and group settings from TTFunnel. It can't be undone. Changes it made in your apps stay in those apps. Answers it gave another agent stay in that agent's chat, and other chats can still mention its name and that it handed them a job. The apps themselves still list TTFunnel as connected until you remove it there.

Tip: Agents you create are yours alone. Teammates don't see them.
