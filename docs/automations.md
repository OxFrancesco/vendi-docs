# Automations

Work that runs on a schedule or after each meeting.

On the site: https://ttfunnel.ai/docs/automations

Ask any agent for something that should happen by itself, and it sets up an automation. There's no form to fill in.

- "An hour before each client meeting, send me the open deal."
- "Every Monday at 9, recap last week's meetings."
- "After each meeting, write down the decisions and next steps."
- "Every weekday at 8:30, prep me for today's meetings."
- "When a deal is won, draft the handover note."
- "When a deal has had no change for 14 days, tell me."

## Built-in automations

Three automations are already there for everyone, at the top of the Automations page under **Meeting assistant**. You don't set anything up, and they don't count toward your questions or your plan's automations. Pressing **Run now** on one counts as a question, like asking.

- **Brief before client meetings**: the day before at 18:00, one brief for all of tomorrow's meetings with people from outside your team. For each one: who's coming, what their company does and what it announced or posted in the last 30 days, what you said last time, the open deal, and questions to ask.
- **Heads-up before meetings**: 30 minutes before each meeting with people from outside your team, a few lines: when it starts and the link to join, who's coming, the goal, and what to remember.
- **Recap after each call**: when your notetaker's notes arrive, the recap, the decisions and the next steps with who owns each. For a client call it also drafts the follow-up email and lists the CRM changes it suggests.

The brief and the heads-up start once [Google Calendar](calendar.md) is connected, and the recap once a notetaker is. Each runs at most 20 times a day. If you already had your own automation after each meeting, the recap starts turned off, so no call is recapped twice.

They go to your [chat app](chat-apps.md) too, the first one you linked, so a heads-up reaches you away from Vendi. Change it to **Only Vendi** or another app in **Edit**.

Change any of them in **Edit**: how long before each meeting, for which meetings (only those with people from outside your team, or every meeting with guests), and the instructions. **Use Vendi's wording** brings back Vendi's own instructions. Or ask: "Remind me 15 minutes before instead", "Brief me for internal meetings too." **Turn off** stops one; built-in automations can't be deleted.

A meeting counts when it has a time, someone else on it, and you haven't declined it. All-day events, focus time and events marked free never count. Someone is from outside your team when they aren't a teammate and their address isn't at your team's work domain.

## When they run

- **On a schedule**: daily, weekdays, weekly or monthly, at your time
- **Once**, at a set time
- **Before each meeting** on your Google Calendar: some minutes before it, or the day before at a time. Vendi reads your calendar every 15 minutes, so a meeting booked at the last minute still gets its run, and one that's moved or cancelled before then gets none. Meetings at the same time share a run, so "the day before at 18:00" is one message for all of tomorrow. Each meeting gets a run once, and an automation runs at most 20 times a day.
- **After each meeting**, when a new meeting of yours has its notes. If the notes take more than 24 hours to arrive, that meeting starts no run.
- **When a deal changes** in the [CRM](ttcrm.md): it is added, it enters a stage you name, it is won or lost, or nothing has changed on it for a number of days. Vendi checks every 5 minutes and starts one run for all the deals that are new since the last check, telling the run which ones.

A deal sets an automation off once for a stage in a day, so moving it back and forth doesn't repeat the run. Deals that come in through an import don't count, and neither does an undo. An automation starts from the moment you make it or resume it: what happened before isn't caught up on. It hears only of the deals you may see.

One run handles up to 20 deals; when more change at once, the rest follow at the next checks. An automation that waits for deals runs at most 24 times a day, and what happens past that waits its turn. Agents you created can't have one yet.

Times follow your time zone in **Settings › Account**. Add "until Friday" or "for two weeks" to give one an end.

## Where the results go

All the runs of an automation share one chat, where you can see each of them. A run starts from its instructions and a digest of what the earlier runs reported, so it tells you only what's new, then posts its answer in the conversation of the agent you asked, under **Ran automation**. Press its name there to see the whole run. The answer can also go to your [chat app](chat-apps.md). Automations can't change anything in your apps unless you allowed it when you set them up, and even then each change waits for you unless Autopilot is on. That covers notes in your notetaker and work an automation hands to a co-worker. Each app says which of its tools only read, and Vendi treats any other as a change, even one whose name sounds like a read, so an automation that can't change anything doesn't get it. An automation that can't change anything can't set up one that can, and it can't pause, edit or delete an automation. The one exception is Executor tools, as below. A change from an automation stays open until its next run, for at least 30 minutes and at most 7 days. They never wait on a question.

Tools you add through Executor follow Executor's own approvals, in automations too. In an automation that can't change anything, Vendi declines what Executor pauses, but a call Executor doesn't pause still runs. Where Executor does pause, the card lasts as long as Executor keeps the call, about 15 minutes.

Ask for one in a group and it [posts in that group](chat-apps.md#in-a-group), and only reads. "Remind me" in a group is the exception: it runs once, reaches you in your private chat, and only reads.

## Manage them

Open **Automations** at the bottom of the sidebar for **Run now**, **Edit**, **Pause** and **Delete**. In a chat app, send `/automations`.

Note: Free includes one automation of your own. Core includes five per person, Pro and Max 25. Built-in automations don't count.
