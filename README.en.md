<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/header.svg">
  <img src="docs/img/topo/en/header.svg" alt="KITSURA VEIL. Network, exposure and VPN on Windows. v0.3.1" width="100%">
</picture>

<sub>[Português](README.md) · **English**</sub>

**See who is talking to your PC, what is open, and whether your IP is exposed.**

<a href="https://github.com/yStaruck/kitsura-veil/releases"><img src="docs/img/topo/en/selos/versao.svg" alt="Version 0.3.1 beta"></a> <a href="EULA.md"><img src="docs/img/topo/en/selos/licenca.svg" alt="Proprietary license, free to use"></a> <img src="docs/img/topo/en/selos/windows.svg" alt="Windows 10 · 11">

### [⬇ Download Kitsura Veil](https://github.com/yStaruck/kitsura-veil/releases/latest)

<sub>Free · no account · no telemetry</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/stats.svg">
  <img src="docs/img/topo/en/stats.svg" alt="5.8 MB installer, engine using about 8 MB of memory, 8 screens and no requests without a click" width="100%">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/hero-m.webp">
  <img src="docs/img/hero.webp" alt="Kitsura Veil in use, with sample data: the opening, Watch, the details of a connection, intruders, exposure, the VPN turning on, network settings and the light theme" width="86%">
</picture>

<sub>Images use sample data.</sub>

<sub>[Install](#install) · [Features](#features) · [FAQ](#faq) · [Changelog](CHANGELOG.md)</sub>

</div>

> The app interface is in Brazilian Portuguese. Button names are shown as they appear on screen.

## Features

Click a screen to expand it. Veil shows what it found and explains why; changing something on the PC always takes your click.

<details open>
<summary><b>1 · Watch (Vigília)</b> — who is talking to your PC right now</summary>

<img src="docs/img/vigilia.webp" alt="Watch: programs on the left, destinations on the right and one connection that deserves attention" width="100%">

**What it shows:** a one-line summary, a map of which programs talk to which destinations and four numbers: active connections, ports open to the network, refused logins and your public IP. The timeline sits beside it.

**How to use it:** click a program on the map to see only its connections, **Ver os motivos** to see the ones that need attention, or a number to open its screen. Drag the globe to turn it and scroll to zoom. `P` pauses the reading.
</details>
<details>
<summary><b>2 · Connections (Conexões)</b> — every program, IP and destination</summary>

<img src="docs/img/conexoes.webp" alt="List of connections with program, destination, port and status" width="100%">

**What it shows:** program, signature, destination (with its name, when Windows knows it), IP, port and status. The warning combines signals such as a missing digital signature, running from a temporary or downloads folder and an unusual port to an unnamed address. It also warns when someone from the internet is connected to a sensitive port on the PC. It asks for your attention; it is not proof of an intrusion.

**How to use it:** filter by program, IP or destination, or tick **só as que pedem atenção** (only those that need attention). Click a row to see the reason, the file and the process number, and **Encerrar programa** (end program) if you want to (it asks you to confirm; Veil does not end Windows components).
</details>
<details>
<summary><b>3 · Ports (Portas)</b> — what is open to the network</summary>

<img src="docs/img/portas.webp" alt="Open ports with explanation, program and reach" width="100%">

**What it shows:** every port that accepts contact, what it is usually for, which program opened it and whether it reaches the network or only this PC. Ports that give access to the computer, such as file sharing and Remote Desktop, are marked for attention when open to the network.

**How to use it:** read the explanation and decide. In most homes the router keeps the internet from reaching these ports. To turn Remote Desktop off, use the setting on the **Rede** (Network) screen.
</details>
<details>
<summary><b>4 · Intruders (Invasores)</b> — attempts to log in to this PC</summary>

<img src="docs/img/invasores.webp" alt="Login attempts from the network, with origin, user and count" width="100%">

**What it shows:** logins over the network or Remote Desktop in the last 30 days, refused and accepted, with origin, user and count. It all comes from the Windows Security log: what Windows did not record does not show up.

**How to use it:** click **Ler como administrador** (read as administrator) and accept the Windows prompt. The top of the screen says whether someone got in or tried to, and what to do. Veil only reads the log and changes nothing. A refused login may just be someone at home typing the wrong password.
</details>
<details>
<summary><b>5 · Exposure (Exposição)</b> — public IP and leaked passwords</summary>

<img src="docs/img/exposicao.webp" alt="Public IP lookup and leaked password check" width="100%">

**What it shows:** the IP that sites see, the country and the IPv6 address, if it is visible too. And whether a password has already appeared in known leaks.

**How to use it:** nothing is looked up on its own. **Consultar meu IP** (check my IP) sends a request to Cloudflare. Under **Senha vazada** (leaked password), type the password and click **Conferir**: only the first 5 characters of its SHA-1 code go to Have I Been Pwned. The password never leaves the PC and is not stored. Not being on the list does not mean the password is strong.
</details>
<details>
<summary><b>6 · VPN</b> — connect with your WireGuard profile</summary>

<img src="docs/img/vpn.webp" alt="VPN with an imported WireGuard profile" width="100%">

**What it shows:** the profile, the server, whether the tunnel covers all traffic or only the profile's networks, and how much was sent and received. Veil warns you when the server stops answering and, with protection on, rebuilds the tunnel by itself. **Testar vazamento** (leak test) checks whether apps, IPv6 or DNS escape outside the VPN.

**How to use it:** click **Importar .conf**, pick the file from your provider and then **Conectar** (Windows asks for administrator rights). Windows encrypts the key. With the VPN on, closing the window keeps Veil in the tray; to quit for good, use **Sair e desligar a VPN** (quit and disconnect).

**Limits:** Veil does not provide a server. DNS stays inside the tunnel when the profile covers all traffic. With those profiles, if the VPN drops, the internet stays closed while Veil reconnects on its own, or until you release it; your home network keeps working, and restarting the PC always releases it. If IPv6 cannot be blocked, the VPN does not turn on.
</details>
<details>
<summary><b>7 · Network (Rede)</b> — DNS, Wi-Fi and settings you can undo</summary>

<img src="docs/img/rede.webp" alt="Current network details and four settings with a switch and undo" width="100%">

**What it shows:** network name and type, security, profile, local IP, router, DNS, IPv6 and the firewall state (read only).

**How to use it:** there are four switches, and turning a switch off undoes it. Windows asks for administrator rights.

- **DNS criptografado (encrypted DNS):** switches this network to Cloudflare DNS, encrypted.
- **Block LLMNR:** closes a name lookup used to capture passwords on shared networks.
- **Turn off Remote Desktop:** do not use it if you access this PC from outside.
- **Treat the network as public:** hides the PC from other devices; network printers and folders may disappear.
</details>
<details>
<summary><b>R · History (Histórico)</b> — what happened and what was done</summary>

<img src="docs/img/historico.webp" alt="History with connections, ports, logins and VPN in time order" width="100%">

**What it shows:** connections that needed attention, ports that opened, networks joined, VPN connects and drops, profiles, programs ended and settings applied or undone. It stays on your PC, up to 2,000 events.

**How to use it:** press `R`. The timeline beside the other screens filters by **suspeitas** (suspicious) or **atenção** (attention).
</details>
<details>
<summary><b>⚙ Settings (Configurações)</b> — alerts, VPN, history, appearance and updates</summary>

<img src="docs/img/configuracoes.webp" alt="Settings in six tabs: General, Appearance, Alerts, VPN, Privacy and About" width="100%">

**What it shows:** six tabs. **Geral** (start with Windows, what closing does, first screen, opening), **Aparência** (theme, motion, globe), **Avisos** (Windows alerts and trusted programs), **VPN** (kill switch, connect on launch, leak test), **Privacidade** (retention, export and erase the timeline) and **Sobre** (updates).

**How to use it:** press `,` or the ⚙ in the bar. `Alt` shows the menus (import profile, send feedback, changelog) and `F11` goes full screen.
</details>
<details>
<summary><b>Opening and light theme</b> — how Veil starts and the paper-and-ink version</summary>

<img src="docs/img/abertura.webp" alt="Opening with the KITSURA seal and the console showing each loading step" width="100%">

The opening shows the real loading steps and takes about 6 seconds. A click or `Esc` skips it; in Settings you can shorten it or turn it off.

<img src="docs/img/claro.webp" alt="Watch in the light theme" width="100%">

The `T` key switches between the dark and light themes.
</details>

## What to expect

| What it does | What it does not do |
|---|---|
| Shows signals and explains each one | Claim an intrusion without proof |
| Asks for administrator rights only for VPN, logins and settings | Replace your antivirus or change the Windows firewall |
| Contacts external services when you click | Provide a VPN server: the profile comes from your provider |

Known limits: drop protection and automatic reconnection only apply to profiles that cover all traffic. If IPv6 cannot be blocked, the VPN does not turn on.

## Install

1. Download `KitsuraVeil-Setup-v0.3.1.exe` from the [latest release](https://github.com/yStaruck/kitsura-veil/releases/latest).
2. The installer is not digitally signed yet, so SmartScreen may warn you. Compare the code below with the `.sha256` file in the release before you continue.

```powershell
(Get-FileHash .\KitsuraVeil-Setup-v0.3.1.exe -Algorithm SHA256).Hash
```

<img src="docs/img/instalador.webp" alt="Kitsura Veil installer, with quick or advanced setup" width="100%">

Requirements: 64-bit Windows 10 or 11 and Microsoft WebView2, which the installer downloads if missing.

## FAQ

<details>
<summary><b>Why does SmartScreen warn me?</b></summary>

The installer is not digitally signed yet. The warning says nothing about what is in the file. Compare the SHA-256 (above) with the `.sha256` from the same release before you continue; if they differ, do not run it.
</details>
<details>
<summary><b>Does it need administrator rights?</b></summary>

Not to look at connections, ports and the network. Windows asks for administrator rights to turn the VPN on, read login attempts and apply network settings.
</details>
<details>
<summary><b>What leaves my PC?</b></summary>

Only what you ask for: the IP lookup, the leaked password check, VPN traffic, encrypted DNS if you turn it on and the Guard download. Details in the [Privacy Policy](PRIVACIDADE.md) (Portuguese).
</details>
<details>
<summary><b>Does it replace my antivirus or firewall?</b></summary>

No. Veil shows what happens on the network. It does not scan files for viruses or change firewall rules.
</details>
<details>
<summary><b>Does the VPN come with a server?</b></summary>

No. You import the `.conf` file from your provider or from your own WireGuard server.
</details>
<details>
<summary><b>How do I uninstall it?</b></summary>

In Windows **Settings › Apps**, look for *Kitsura Veil*. The uninstaller offers to delete the saved history and profiles.
</details>

## The family

[Kitsura Guard](https://github.com/yStaruck/kitsura-guard) handles cleanup, protection and performance. Each app has a shortcut to the other in its menu.

[Changelog](CHANGELOG.md) · [Privacy](PRIVACIDADE.md) · [Security](SECURITY.md) · [Terms](EULA.md) (in Portuguese)

<sub>WireGuard is a registered trademark of Jason A. Donenfeld. Kitsura Veil is not affiliated with or endorsed by the WireGuard project.</sub>
