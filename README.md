# Storm Desk

**Run your own weather service/office for [ProtoManly's Weather Mod](https://modrinth.com/mod/protomanlys-weather).**

This repository is for **bug reports and feature requests**. The mod's source code isn't published here.

**Download:** [Modrinth](https://modrinth.com/mod/stormdesk) · [CurseForge](CURSEFORGE-LINK) (NOT ON CURSEFORGE YET, although there are more mentions of it on this page.)

> Not related to the "EAS Addon for ProtoManly's Weather Mod", which is a different mod by a different author.

---

## Requirements

| | Version |
|---|---|
| Minecraft | 1.21.1 |
| NeoForge | 21.1.229 or newer |
| ProtoManly's Weather (PMWeather) | 0.17 or newer |
| Veil | Required by PMWeather |

Install Storm Desk on the **server and on every player's game**.

---

## Reporting a bug

**First, search the [existing issues](../../issues?q=is%3Aissue)**, including closed ones, in case it's already known or fixed.

Then [open a new issue](../../issues/new) and include:

1. **Versions** of Storm Desk, PMWeather and NeoForge. They're in the Mods list on the title screen.
2. **Where it happened:** singleplayer, a LAN world or a dedicated server.
3. **Other mods** you're running, especially ones that change rendering, sound or worldgen (Sodium/Embeddium, Iris/Oculus and so on).
4. **What you did, what you expected, and what happened instead.** Step-by-step is best, for example: "placed an office computer, linked it to a 3×3 antenna, sent a Tornado Warning, and the radio popup never showed".
5. **Your log or crash report:**
   - **Crash:** the newest file in `.minecraft/crash-reports/`
   - **No crash:** `.minecraft/logs/latest.log` from the session where it happened
   - **Server problem:** the server's `logs/latest.log`

   Upload the file to [mclo.gs](https://mclo.gs) and paste the link. Don't paste the whole log into the issue.
6. **Screenshots or a short video** if it's a visual or sound problem.

### Voice problems

If the radio voice doesn't speak, also include:
- Your operating system (Windows, macOS or Linux).
- Which voice you picked: **Bryce** or **eSpeak**.
- What *Mods → Storm Desk → Config → NWS Voices* shows: Installed, Not installed or an error.
- Any lines in `latest.log` that mention `Piper`, `eSpeak` or `TTS`.

---

## Suggesting a feature

Ideas are welcome! [Open an issue](../../issues/new) and tell us:
- **What you'd like to do** in-game, and why.
- **How you picture it working**, for example which app, block or command it belongs to.

Real-world examples help a lot, such as how the NWS, Weather Radio or EAS handle something.

---

## Please don't post

- Passwords, IP addresses of private servers, or Discord webhook URLs. If a log or config contains them, remove them first.
- Personal information about yourself or other players.

---

## Common questions

**Do I need a voice downloaded to use the mod?**
No. Alerts still play the tones and show the text. The voice is a separate optional download the first time you start the game, or later from *Mods > Storm Desk > Config > NWS Voices*.

**Why does my hobbyist computer show no storms?**
Storm markers on hobbyist computers only appear after an EAS office **publishes** its tracking with the Publish checkbox on the office radar. Rain and wind colors always show.

**Why didn't a player get my alert?**
They must be inside the warned area *and* inside your antenna's coverage. They also need a Weather Radio in their inventory for the popup and sound, without one they only get a chat line, if the server allows it.

**The world map is mostly empty.**
The map only shows places someone has explored. Server ops can run `/eas admin mapfill` near an office computer to fill in its coverage area from the world seed.

**Can I use it in a modpack?**
Yes! Please download it from Modrinth or CurseForge instead of re-uploading the jar, and link back to the mod page.

---

## License

Storm Desk is **All Rights Reserved**. Please don't re-upload, rename or redistribute the mod or its code. Modpacks that download it from Modrinth or CurseForge are welcome.
