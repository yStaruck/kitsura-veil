<a id="portugues"></a>

<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header.svg">
  <img src="docs/img/topo/header.svg" alt="KITSURA Veil. Rede, exposição e VPN no Windows. v0.1.0" width="100%">
</picture>

<sub>**Português** · [English ▾](#english)</sub>

**Veja quem está falando com o seu PC, o que está aberto e se o seu IP está exposto.**

[![Última versão](https://img.shields.io/github/v/release/yStaruck/kitsura-veil?style=for-the-badge&label=vers%C3%A3o&color=4c86f5&labelColor=07090f)](https://github.com/yStaruck/kitsura-veil/releases)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-Propriet%C3%A1ria_(gratuito)-f5b942?style=for-the-badge&labelColor=07090f)](EULA.md)
![Windows](https://img.shields.io/badge/Windows-10_·_11-4c86f5?style=for-the-badge&labelColor=07090f)

### [⬇ Baixar o Kitsura Veil](https://github.com/yStaruck/kitsura-veil/releases/latest)

<sub>Gratuito · sem conta · sem telemetria</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/stats.svg">
  <img src="docs/img/topo/stats.svg" alt="Instalador de 2,5 MB, motor com cerca de 8 MB de memória, 8 telas e nenhum envio sem clique" width="100%">
</picture>

<img src="docs/img/vigilia.webp" alt="Vigília com dados de exemplo: programas à esquerda, destinos à direita e uma conexão que merece atenção" width="100%">

<sub>Imagens com dados de exemplo.</sub>

</div>

## Recursos

<table>
<tr><td width="50%"><img src="docs/img/conexoes.webp" alt="Lista de conexões por programa" width="100%"></td><td width="50%"><img src="docs/img/invasores.webp" alt="Tentativas de login vindas da rede" width="100%"></td></tr>
<tr><td><b>Conexões e portas</b><br>Cada programa, para onde ele fala e quem o assina. O aviso vem sempre com o motivo.</td><td><b>Invasores</b><br>Tentativas de entrar no PC pela rede nos últimos 30 dias, lidas do registro do Windows.</td></tr>
<tr><td><img src="docs/img/exposicao.webp" alt="IP público e senhas vazadas" width="100%"></td><td><img src="docs/img/vpn.webp" alt="VPN com perfil WireGuard" width="100%"></td></tr>
<tr><td><b>Exposição</b><br>Seu IP público e a consulta de senha vazada, sem que a senha saia do PC.</td><td><b>VPN</b><br>Importe o <code>.conf</code> do seu provedor. A chave fica cifrada pelo Windows e o DNS fica preso ao túnel quando o perfil cobre todo o tráfego.</td></tr>
</table>

<details>
<summary><b>Rede e tema claro</b></summary>

<img src="docs/img/rede.webp" alt="Ajustes de rede com desfazer" width="100%">

<img src="docs/img/claro.webp" alt="O mesmo aplicativo no tema claro" width="100%">

</details>

## O que esperar

| O que faz | O que não faz |
|---|---|
| Mostra sinais e explica cada um | Afirmar que houve invasão sem prova |
| Pede administrador só para VPN, logins e ajustes | Trocar seu antivírus ou mexer no firewall do Windows |
| Consulta serviços externos quando você clica | Fornecer servidor de VPN: o perfil é do seu provedor |

Limite conhecido: se a VPN cair, o tráfego volta pela conexão comum e o Veil avisa. Ainda não há bloqueio automático da internet.

## Instalar

1. Baixe `KitsuraVeil-Setup-v0.1.0.exe` na [última Release](https://github.com/yStaruck/kitsura-veil/releases/latest).
2. O instalador ainda não tem assinatura digital, então o SmartScreen pode avisar. Confira o código abaixo com o arquivo `.sha256` da Release antes de continuar.

```powershell
(Get-FileHash .\KitsuraVeil-Setup-v0.1.0.exe -Algorithm SHA256).Hash
```

Requisitos: Windows 10 ou 11 de 64 bits e Microsoft WebView2, que o instalador baixa se faltar.

## A família

O [Kitsura Guard](https://github.com/yStaruck/kitsura-guard) cuida de limpeza, proteção e desempenho. Cada um tem um atalho para o outro no menu.

[Novidades](CHANGELOG.md) · [Privacidade](PRIVACIDADE.md) · [Segurança](SECURITY.md) · [Contrato de uso](EULA.md)

<sub>WireGuard é marca registrada de Jason A. Donenfeld. O Kitsura Veil não é afiliado nem endossado pelo projeto WireGuard.</sub>

---

<a id="english"></a>

<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/header.svg">
  <img src="docs/img/topo/en/header.svg" alt="KITSURA Veil. Network, exposure and VPN on Windows. v0.1.0" width="100%">
</picture>

<sub>[Português ▴](#portugues) · **English**</sub>

**See who is talking to your PC, what is open, and whether your IP is exposed.**

[![Latest version](https://img.shields.io/github/v/release/yStaruck/kitsura-veil?style=for-the-badge&label=version&color=4c86f5&labelColor=07090f)](https://github.com/yStaruck/kitsura-veil/releases)
[![License](https://img.shields.io/badge/license-Proprietary_(free)-f5b942?style=for-the-badge&labelColor=07090f)](EULA.md)
![Windows](https://img.shields.io/badge/Windows-10_·_11-4c86f5?style=for-the-badge&labelColor=07090f)

### [⬇ Download Kitsura Veil](https://github.com/yStaruck/kitsura-veil/releases/latest)

<sub>Free · no account · no telemetry</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/en/m/stats.svg">
  <img src="docs/img/topo/en/stats.svg" alt="2.5 MB installer, engine using about 8 MB of memory, 8 screens and no requests without a click" width="100%">
</picture>

<img src="docs/img/vigilia.webp" alt="Watch screen with sample data: programs on the left, destinations on the right and one connection that deserves attention" width="100%">

<sub>The interface is in Portuguese. Images use sample data.</sub>

</div>

## Features

<table>
<tr><td width="50%"><img src="docs/img/conexoes.webp" alt="Connections by program" width="100%"></td><td width="50%"><img src="docs/img/invasores.webp" alt="Login attempts from the network" width="100%"></td></tr>
<tr><td><b>Connections and ports</b><br>Every program, where it connects and who signed it. Warnings always come with the reason.</td><td><b>Intruders</b><br>Attempts to log in over the network in the last 30 days, read from the Windows log.</td></tr>
<tr><td><img src="docs/img/exposicao.webp" alt="Public IP and leaked passwords" width="100%"></td><td><img src="docs/img/vpn.webp" alt="VPN with a WireGuard profile" width="100%"></td></tr>
<tr><td><b>Exposure</b><br>Your public IP and a leaked password check that never sends the password.</td><td><b>VPN</b><br>Import the <code>.conf</code> from your provider. Windows encrypts the key, and DNS stays inside the tunnel when the profile covers all traffic.</td></tr>
</table>

<details>
<summary><b>Network and light theme</b></summary>

<img src="docs/img/rede.webp" alt="Network settings with undo" width="100%">

<img src="docs/img/claro.webp" alt="The same app in the light theme" width="100%">

</details>

## What to expect

| What it does | What it does not do |
|---|---|
| Shows signals and explains each one | Claim an intrusion without proof |
| Asks for administrator rights only for VPN, logins and settings | Replace your antivirus or change the Windows firewall |
| Contacts external services when you click | Provide a VPN server: the profile comes from your provider |

Known limit: if the VPN drops, traffic returns to your normal connection and Veil warns you. There is no automatic internet block yet.

## Install

1. Download `KitsuraVeil-Setup-v0.1.0.exe` from the [latest release](https://github.com/yStaruck/kitsura-veil/releases/latest).
2. The installer is not digitally signed yet, so SmartScreen may warn you. Compare the code below with the `.sha256` file in the release before you continue.

```powershell
(Get-FileHash .\KitsuraVeil-Setup-v0.1.0.exe -Algorithm SHA256).Hash
```

Requirements: 64-bit Windows 10 or 11 and Microsoft WebView2, which the installer downloads if missing.

## The family

[Kitsura Guard](https://github.com/yStaruck/kitsura-guard) handles cleanup, protection and performance. Each app has a shortcut to the other in its menu.

[Changelog](CHANGELOG.md) · [Privacy](PRIVACIDADE.md) · [Security](SECURITY.md) · [Terms](EULA.md) (in Portuguese)

<sub>WireGuard is a registered trademark of Jason A. Donenfeld. Kitsura Veil is not affiliated with or endorsed by the WireGuard project.</sub>
