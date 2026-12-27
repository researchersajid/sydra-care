<p align="center">
  <img src="images/banner.png" alt="Sydra Care — Eye Rest, Water &amp; Focus Reminders" width="100%">
</p>

<h1 align="center">Sydra Care — Eye Rest, Water &amp; Focus Reminders</h1>

<p align="center"><strong>Gentle breaks for deep work.</strong></p>

<p align="center">
  Eye rest · Drink water · Focus timer — three calm reminders in one quiet extension,
  on a rhythm <strong>you</strong> set yourself.
</p>

<p align="center">
  <code>code --install-extension researchersajid.sydra-care</code>
</p>

---

If you searched for an **eye-rest reminder**, a **drink-water reminder**, or a
**Pomodoro-style focus timer**, Sydra Care is all three together — made for
developers who sit in front of a screen for hours and forget to look away,
drink water, or take a real break.

<p align="center">
  <img src="images/tutorial-overview.gif" alt="Sydra Care overview — set your rhythm, then gentle eye, water and focus reminders" width="100%">
</p>

## What it does

| Reminder | Default | What happens |
| --- | --- | --- |
| **Eye rest** | Every 20 minutes | A gentle reminder to follow the **20-20-20 rule**: look at something far away for 20 seconds. |
| **Water** | Every 45 minutes | A reminder to drink a glass of water and stretch a little. |
| **Focus** | Every 25 minutes | Your focus session is complete — take a real break before the next round. |

Every interval is yours to change: **hours and minutes**, exactly how you like it.

<p align="center">
  <img src="images/panel.png" alt="Sydra Care panel with Eye rest, Water and Focus cards" width="100%">
</p>

## Step by step: set your own rhythm

<p align="center">
  <img src="images/tutorial-set-your-rhythm.gif" alt="Tutorial — change the Eye rest interval and save your schedule" width="100%">
</p>

1. **Install** Sydra Care from the Marketplace (or run
   `code --install-extension researchersajid.sydra-care`).
2. **Open the panel** — click the **Sydra Care eye icon** in the activity bar
   on the left, or press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS) and run
   **`Sydra Care: Open Panel`**.
3. You will see three cards: **Eye rest**, **Water**, and **Focus**. Each card
   shows a live countdown and a progress bar.
4. **Set the time your way.** On each card, use the **Every [hr] [min]**
   steppers — for example Eye rest every `0 hr 30 min`, Water every
   `1 hr 0 min`, Focus every `0 hr 50 min`. You can also type the numbers
   directly.
5. **Turn any reminder on or off** with the switch at the top-right of its card.
   An off reminder disappears from the status bar.
6. Click **Save schedule**. You will see “Schedule saved” — your rhythm is
   remembered every time you open VS Code.

That is it. From now on Sydra Care quietly counts down in the background.

## Step by step: when a reminder comes

<p align="center">
  <img src="images/tutorial-reminders.gif" alt="Tutorial — eye, water and focus notifications with Done and Snooze" width="100%">
</p>

1. When the time is up, a **gentle chime** plays — a different soft tone for
   eye, water, and focus — so you notice it even when VS Code is not focused.
2. A notification appears, for example:
   *“Sydra Care: Time for an eye break — look at something far away for 20 seconds.”*
3. Choose what to do right from the notification:
   - **Done** / **Take break** — the timer starts again from the beginning.
   - **Snooze 5m** (eye), **Remind in 10m** (water), or **Keep going 10m**
     (focus) — Sydra Care reminds you again after that short delay.
   - Dismissing the notification also restarts the rhythm.

## Always visible, never in the way

- The **status bar** always shows your next **eye, water, and focus
  countdowns**. Click any of them to open the panel.
- **Pause all** when you are in a meeting, presenting, or screen-sharing —
  resume when you are ready. Your countdowns wait for you.
- **Reset timer** or **Snooze 5m** on any single card, any time.

## Sound: on, off, and test

- **Reminder sound** switch in the panel — turn the chime on or off.
- **Test sound** button in the panel — hear the chime before you rely on it.
- Commands: `Sydra Care: Turn Reminder Sound On/Off` and
  `Sydra Care: Test Reminder Sound`.
- Setting: `sydraCare.sound.enabled` (default `true`).
- If no sound player is available on your system, Sydra Care stays silent and
  the notification still shows — nothing breaks.

## Commands

Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and type **Sydra Care**:

| Command | What it does |
| --- | --- |
| `Sydra Care: Open Panel` | Open the Eye · Water · Focus panel |
| `Sydra Care: Pause All Reminders` | Pause every countdown |
| `Sydra Care: Resume All Reminders` | Resume where you left off |
| `Sydra Care: Reset All Timers` | Start all three timers again |
| `Sydra Care: Turn Reminder Sound On/Off` | Toggle the reminder chime |
| `Sydra Care: Test Reminder Sound` | Play the chime once |

## Settings

Everything in the panel is also in VS Code Settings (`Ctrl+,` / `Cmd+,`,
search **Sydra Care**):

| Setting | Default | Meaning |
| --- | --- | --- |
| `sydraCare.eye.enabled` | `true` | Eye-rest reminder on/off |
| `sydraCare.eye.hours` / `sydraCare.eye.minutes` | `0` / `20` | Eye-rest interval |
| `sydraCare.water.enabled` | `true` | Water reminder on/off |
| `sydraCare.water.hours` / `sydraCare.water.minutes` | `0` / `45` | Water interval |
| `sydraCare.focus.enabled` | `true` | Focus reminder on/off |
| `sydraCare.focus.hours` / `sydraCare.focus.minutes` | `0` / `25` | Focus session length |
| `sydraCare.sound.enabled` | `true` | Gentle chime on/off |

Example — eye rest every 30 minutes, water every hour, in `settings.json`:

```json
{
  "sydraCare.eye.minutes": 30,
  "sydraCare.water.hours": 1,
  "sydraCare.water.minutes": 0
}
```

## Why developers like it

- **One extension, three habits** — eyes, water, and focus together, instead
  of three separate reminder extensions.
- **Your rhythm, not a fixed rule** — set hours and minutes for each reminder.
- **Calm, not annoying** — a soft chime and one notification, with snooze.
- **Beautiful and simple** — a clean panel, live countdowns, no clutter.
- **Private by design** — no account, no tracking, no network. Everything
  runs locally in your editor.

## FAQ

**Does it work if VS Code is in the background?**
Yes — the chime plays through your operating system, and the notification
waits for you in VS Code.

**Can I turn off only one reminder?**
Yes. Use the switch on that card (for example, keep Eye rest and Focus, turn
Water off).

**I am in a meeting. How do I stop reminders for a while?**
Click **Pause all** in the panel, or run `Sydra Care: Pause All Reminders`.
Resume any time — countdowns continue where they stopped.

**Is it free?**
Yes, free and open source (MIT).

## Privacy

No account, no tracking, no network. Everything runs locally in your editor.

---

Created by **Md. Sajedur Rahman** — also the creator of
[Sydra Themes](https://marketplace.visualstudio.com/items?itemName=researchersajid.sydra-themes)
(50 VS Code themes in one extension) and the Sydra language.

GitHub: https://github.com/researchersajid/sydra-care
