<div align="center">

# ⏰ Wake-Up Nudge

### The alarm went off, but someone is still in the room. Say something.

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.5%2B-41BDF5?logo=homeassistant&logoColor=white) ![Companion app](https://img.shields.io/badge/Companion%20app-next%20alarm-27AE60) ![Status](https://img.shields.io/badge/status-untested-yellow)

</div>

---

## ✨ What it does

| 🕒 When | 🔧 What happens |
|---|---|
| A phone's next alarm time arrives, on the days you pick | **1.** Waits the number of minutes you set (10 by default) |
| | **2.** Checks the room's presence sensor |
| | **3.** If someone is still there, speaks your message on a speaker |

If the room is empty after the wait, nothing happens.

**The wait counts from the alarm time, not from when the alarm is dismissed.** The next-alarm sensor only holds the scheduled time, so Home Assistant can't see a dismiss or a snooze. A snoozed alarm still gets the nudge at alarm time plus the delay.

---

## 📦 Requirements

- Home Assistant **2026.5 or newer**
- The Home Assistant Companion app on the Android phone, with the **Next alarm** sensor turned on (Settings → Companion app → Manage sensors → Next alarm). It reads the Google Clock app's alarm. Other clock apps may not report it.
- A presence or occupancy `binary_sensor` in the room
- A speaker (`media_player`) and a text-to-speech engine

---

## 🚀 Setup in 3 steps

1. **Import the blueprint.** Settings → Automations & scenes → Blueprints → Import Blueprint, then paste the raw URL of `blueprints/automation/alarm_wake_nudge.yaml`.
2. **Create an automation from it.** Pick the alarm sensor, presence sensor, speaker and TTS engine.
3. **Test it.** Set an alarm two minutes ahead, set the delay to 1, stay in the room, and listen.

---

## 🔁 Inputs

| Input | What to put | Default |
|---|---|---|
| Next alarm sensor | The phone's `sensor.<phone>_next_alarm` | none, required |
| Room presence sensor | The bedroom presence `binary_sensor` | none, required |
| Speaker | The bedroom `media_player` | none, required |
| Text-to-speech engine | A `tts.` entity | none, required |
| Message | What to say | "Good morning! Time to get up." |
| Minutes after the alarm time | How long to wait | `10` |
| Days it runs | Weekdays to run on | Monday to Friday |

---

## 📋 Status

- **Not tested yet.** It has not been imported into a clean instance, and it has not run against a real alarm.
- The wait is a `delay`, so a Home Assistant restart during those minutes cancels that morning's nudge.
- An alarm further than 24 hours away is fine: the trigger fires at the alarm time, and the days filter is checked at that moment.

<div align="center">

[🏠 Overview](../README.md) · [🤖 Automations](../automations/README.md) · [📜 Scripts](../scripts/README.md) · [🧩 Blueprints](../blueprints/README.md) · [📦 Packages](../packages/README.md) · [📊 Dashboards](../dashboards/README.md) · [📚 Docs](getting-started.md)

</div>
