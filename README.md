<a href="https://blackwellcode.site"><img src="assets/hero.svg" width="100%" alt="Blackwellcode: software for the machines I run myself. Behind the name, screenshots of the projects below move past."></a>

A stream archive on a Linux server, small Windows tools and World of Warcraft addons. Everything moving up there is a real screenshot of a project on this page.

Graz, Austria. **Open to remote roles** in backend, Windows tooling and operations: [blackwellcode.site](https://blackwellcode.site)

## StreamVault

<a href="https://github.com/Blackwellcode/streamvault"><img src="assets/streamvault-apps.svg" width="100%" alt="StreamVault plays a recording next to its chat, in the browser and in the Android app"></a>

**Live streams disappear. This keeps them, with the chat.** StreamVault records Twitch and YouTube on your own server and plays every recording back next to its chat. Cut clips, decide who may watch what, watch in the browser, on Android or on Windows.

[**See the project**](https://github.com/Blackwellcode/streamvault) or [**download the apps**](https://github.com/Blackwellcode/streamvault/releases/latest)

## More to try

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Blackwellcode/winsec-audit"><img src="assets/winsec.svg" width="100%" alt="winsec-audit: 49 read-only checks in ten areas"></a>
<h3><a href="https://github.com/Blackwellcode/winsec-audit">winsec-audit</a></h3>
How safe is this Windows PC? One script answers with 49 checks and a report, and changes nothing. A test on every commit proves that.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Blackwellcode/ultra-light-rgb-control"><img src="assets/rgb.svg" width="100%" alt="Ultra Light RGB Control: themes for the AIO display with CPU and GPU temperature"></a>
<h3><a href="https://github.com/Blackwellcode/ultra-light-rgb-control">Ultra Light RGB Control</a></h3>
Twelve themes for the display on your CPU cooler, and lights that follow the temperature. 0.15&nbsp;% CPU and 58&nbsp;MB memory instead of a vendor suite.<sup>1</sup>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/Blackwellcode/ultima-leveling-xp"><img src="assets/ultima.svg" width="100%" alt="Ultima Leveling XP: current step, bonuses and direction arrow in the game"></a>
<h3><a href="https://github.com/Blackwellcode/ultima-leveling-xp">Ultima Leveling XP</a></h3>
From level 1 to 60 in WoW Forever without a second screen: the next step, an arrow and a travel planner. Free on CurseForge and Wago.
</td>
<td valign="top">
<a href="https://github.com/Blackwellcode/BlackwellUI"><img src="assets/blackwellui.svg" width="100%" alt="BlackwellUI: unit frames, damage meter, run clock and boss schedule in the game"></a>
<h3><a href="https://github.com/Blackwellcode/BlackwellUI">BlackwellUI</a></h3>
The whole HUD for Azeroth Survivors: damage meter, run clock, boss schedule and unit frames, with more than 200 settings in 14 languages.
</td>
</tr>
<tr>
<td colspan="2">
<a href="https://github.com/Blackwellcode/requiem-desktop"><img src="assets/requiem.svg" width="100%" alt="Requiem: a gothic Windows 11 desktop with a large weekday clock"></a>
<h3><a href="https://github.com/Blackwellcode/requiem-desktop">Requiem</a></h3>
A gothic Windows 11 desktop with clock, dock, terminal and prompt. One script puts it on, one takes it off again.
</td>
</tr>
</table>

## How I build

- **Claims are tested.** winsec-audit compares the state of the system before and after each test run. If the script changes anything, [the test fails](https://github.com/Blackwellcode/winsec-audit/blob/main/tests/Test-Smoke.ps1).
- **Installers are installed.** Every change to StreamVault runs its installer on a [fresh Linux machine](https://github.com/Blackwellcode/streamvault/blob/main/.github/workflows/ci.yml), more than once.
- **Numbers are measured.** They come from real runs, with version and hardware.

I work with Python, Flask, SQLite, FFmpeg, Nginx, Docker and GitHub Actions; Kotlin with Compose; PowerShell and C# on .NET 8; Lua for addons. Outside GitHub also Next.js, TypeScript and PostgreSQL.

## Support

Everything here is free. If one of these is useful to you, a star helps others find it, and a coffee pays for the evenings that go into the next version.

<a href="https://buymeacoffee.com/blackwellcode"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=0d1117" alt="Buy me a coffee" height="44"></a>

<sub><sup>1</sup> Measured with version 0.2.0 on a Ryzen 7 9800X3D.</sub>
