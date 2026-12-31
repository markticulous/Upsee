# Upsee

**A UPS monitor for Windows.** If your PC is on a UPS (battery backup) with a USB cable, Upsee shows what the UPS is doing, keeps a history of power outages and energy use, and can put the PC to sleep, hibernate it, or shut it down before the battery runs out.

<p align="center"><img src="images/overview.webp" alt="The Upsee window on its Overview page: the UPS is on mains, with its load, runtime, charge, and voltages, a graph of the load, the last outage, and the devices on the battery outlets" width="560"></p>

> **Tried on one UPS model so far.** If something does not work the way you expect, please [open an issue](https://github.com/markticulous/Upsee/issues).

## Which UPSes

Upsee reads any UPS that follows the USB HID Power Device standard. It has been tried only on a **CyberPower CP850PFCLCD**.

**Do you have an APC, Eaton, Tripp Lite, or other UPS?** Please [open an issue](https://github.com/markticulous/Upsee/issues) with the model and say what Upsee shows, what is missing, and what looks wrong compared with the UPS's own display. Please leave out its serial number.

A UPS does not have to report everything. What yours does not report is left out.

**Upsee never sends commands to the UPS.** It only reads it.

## Download

**[⬇ Download Upsee for Windows](https://github.com/markticulous/Upsee/releases/latest)**, then run **`Upsee-win-Setup.exe`**.

- Installs for your Windows account only.
- If Windows says **"Windows protected your PC"**, click **More info → Run anyway**. Upsee is new and is not code-signed yet.
- If double-clicking does nothing, Windows has blocked the download: right-click the file → **Properties** → tick **Unblock** → **OK**, then run it again.
- Needs Windows 10 or 11 and a UPS connected by USB. If your PC does not have the .NET 10 Desktop Runtime, the installer asks to fetch it: choose **Install**. Windows may ask for permission, and this step can take a few minutes.

Upsee updates itself. It looks once a day, installs when none of its windows are open, and never installs in a power outage.

## What it does

- **Overview:** on mains or on battery, load, runtime, charge, and voltages, with a live graph of the load.
- **Outage history:** when each outage, voltage boost, and overload happened, how long it lasted, and how it ended.
- **Energy and cost:** graphs of load and input voltage by day, week, month, or year, the energy used (an estimate), and its cost at your price per kWh, or at your own prices by time of day and season. Hours of known electricity plans in Canada, the United States, the United Kingdom, Australia, and New Zealand can be filled in for you; you type the prices from your bill.
- **Battery age:** enter the day the battery was fitted to see its age, and how much charge each longer outage used.
- **Notices** when the power fails and comes back, when the battery is low, and when the UPS is overloaded or disconnected.
- **Battery low:** the tray icon blinks faster as the charge falls, and a voice says so. You can turn the voice off.
- **Outage actions, off until you turn them on:** sleep, hibernate, or shut down after a time on battery, or at a low charge or runtime. A 60-second countdown lets you cancel, and a program of your choice can run first. A shutdown closes programs that do not respond, and unsaved work in them is lost.

The full **User Guide** opens from **User Guide** in Upsee's window.

## What to know before you rely on it

- **Upsee works only while someone is signed in to Windows** (a locked screen counts). With nobody signed in, it does nothing.
- **The Windows battery icon.** Windows shows its own battery icon for a UPS, and Upsee can hide it. While it is hidden, Windows sees no battery and does not act when the battery runs low: **Upsee is then your only protection**, and only while it is running. Hiding and showing the icon asks for administrator permission.
- **Uninstalling** with the icon hidden asks one Windows question, to put the battery driver back on the UPS. Say yes. If you said no, install Upsee again, show the icon in **Settings → UPS**, and uninstall. Your settings and history stay in `%AppData%\Upsee`.

## Voices

The battery warning uses the voices that come with Windows, in your Windows display language where Upsee has the words and Windows has a voice, and in English otherwise. The words in languages other than English have not been checked by native speakers: [corrections are welcome](https://github.com/markticulous/Upsee/issues).

## Your privacy

- Your settings and history stay on your PC. There is no Upsee account or cloud.
- No tracking, no analytics. The network is used only to check for updates, to get the newest list of known electricity plans (the same file for everyone, so it says nothing about you), to open pages when you click for them, and to confirm your support on Ko-fi if you ask for that.

## Support Upsee

Upsee is free and always will be, with no ads and no tracking. If it gives you peace of mind, you can [buy me a coffee on Ko-fi](https://ko-fi.com/markticulous) ([why I build these](https://markticulous.com/support/?app=upsee)). Supporters are thanked in [SUPPORTERS.md](SUPPORTERS.md).

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/markticulous/Upsee/issues).

---

<sub>A Markticulous build · © Markticulous</sub>
