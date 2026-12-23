<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header.svg">
  <img src="docs/img/topo/header.svg" alt="KITSURA VEIL. Rede, exposição e VPN no Windows. v0.3.1" width="100%">
</picture>

<sub>**Português** · [English](README.en.md)</sub>

**Veja quem está falando com o seu PC, o que está aberto e se o seu IP está exposto.**

<a href="https://github.com/yStaruck/kitsura-veil/releases"><img src="docs/img/topo/selos/versao.svg" alt="Versão 0.3.1 beta"></a> <a href="EULA.md"><img src="docs/img/topo/selos/licenca.svg" alt="Licença proprietária, uso gratuito"></a> <img src="docs/img/topo/selos/windows.svg" alt="Windows 10 · 11">

### [⬇ Baixar o Kitsura Veil](https://github.com/yStaruck/kitsura-veil/releases/latest)

<sub>Gratuito · sem conta · sem telemetria</sub>

<br>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/stats.svg">
  <img src="docs/img/topo/stats.svg" alt="Instalador de 5,8 MB, motor com cerca de 8 MB de memória, 8 telas e nenhum envio sem clique" width="100%">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/hero-m.webp">
  <img src="docs/img/hero.webp" alt="O Kitsura Veil em uso, com dados de exemplo: a abertura, a Vigília, o detalhe de uma conexão, invasores, exposição, a VPN ligando, os ajustes de rede e o tema claro" width="86%">
</picture>

<sub>Imagens com dados de exemplo.</sub>

<sub>[Instalar](#instalar) · [Recursos](#recursos) · [FAQ](#perguntas-frequentes) · [Novidades](CHANGELOG.md)</sub>

</div>

## Recursos

Clique para abrir cada tela. O Veil mostra o que encontrou e explica o motivo; mudar alguma coisa no PC é sempre um clique seu.

<details open>
<summary><b>1 · Vigília</b> — quem fala com o seu PC agora</summary>

<img src="docs/img/vigilia.webp" alt="Vigília: programas à esquerda, destinos à direita e uma conexão que merece atenção" width="100%">

**O que mostra:** um resumo em uma frase, o mapa de quais programas falam com quais destinos e quatro números: conexões ativas, portas abertas na rede, logins recusados e o seu IP público. Ao lado fica a linha do tempo.

**Como usar:** clique num programa do mapa para ver só as conexões dele, em **Ver os motivos** para ver as que pedem atenção, ou num número para abrir a tela correspondente. Arraste o globo para girar e use a roda do mouse para aproximar. `P` pausa a leitura.
</details>
<details>
<summary><b>2 · Conexões</b> — cada programa, IP e destino</summary>

<img src="docs/img/conexoes.webp" alt="Lista de conexões com programa, destino, porta e estado" width="100%">

**O que mostra:** programa, assinatura, destino (com o nome, quando o Windows o conhece), IP, porta e estado. O aviso junta sinais como falta de assinatura digital, execução a partir de pasta temporária ou de downloads e porta incomum para um endereço sem nome. Também avisa quando alguém da internet está conectado a uma porta sensível do PC. É um pedido de atenção, não uma prova de invasão.

**Como usar:** filtre por programa, IP ou destino, ou marque **só as que pedem atenção**. Clique numa linha para ver o motivo, o arquivo e o número do processo, e **Encerrar programa** se quiser (pede confirmação; componentes do Windows o Veil não encerra).
</details>
<details>
<summary><b>3 · Portas</b> — o que está aberto para a rede</summary>

<img src="docs/img/portas.webp" alt="Portas abertas com explicação, programa e alcance" width="100%">

**O que mostra:** cada porta que aceita contato, para que ela costuma servir, qual programa a abriu e se o alcance é a rede ou só este PC. Portas de acesso ao computador, como compartilhamento de arquivos e Área de Trabalho Remota, aparecem com atenção quando estão abertas para a rede.

**Como usar:** leia a explicação e decida. Na maioria das casas o roteador impede que a internet chegue até essas portas. Para desligar a Área de Trabalho Remota, use o ajuste na tela **Rede**.
</details>
<details>
<summary><b>4 · Invasores</b> — tentativas de entrar neste PC</summary>

<img src="docs/img/invasores.webp" alt="Tentativas de login vindas da rede, com origem, usuário e quantidade" width="100%">

**O que mostra:** logins pela rede ou pela Área de Trabalho Remota nos últimos 30 dias, recusados e aceitos, com origem, usuário e quantidade. Tudo vem do registro de Segurança do Windows: o que ele não registrou não aparece.

**Como usar:** clique em **Ler como administrador** e aceite o aviso do Windows. O topo da tela responde se alguém entrou ou tentou entrar e o que fazer. O Veil só lê o registro, não altera nada. Um login recusado pode ser apenas uma senha errada de alguém da casa.
</details>
<details>
<summary><b>5 · Exposição</b> — IP público e senhas vazadas</summary>

<img src="docs/img/exposicao.webp" alt="Consulta do IP público e de senha vazada" width="100%">

**O que mostra:** o IP que os sites veem, o país e o IPv6, se ele também estiver visível. E se uma senha já apareceu em vazamentos conhecidos.

**Como usar:** nada é consultado sozinho. **Consultar meu IP** faz um pedido à Cloudflare. Em **Senha vazada**, digite a senha e clique em **Conferir**: só os 5 primeiros caracteres do código SHA-1 dela vão para o Have I Been Pwned. A senha não sai do PC nem é guardada. Não aparecer na lista não quer dizer que a senha é forte.
</details>
<details>
<summary><b>6 · VPN</b> — conectar com o seu perfil WireGuard</summary>

<img src="docs/img/vpn.webp" alt="VPN com um perfil WireGuard importado" width="100%">

**O que mostra:** o perfil, o servidor, se o túnel cobre todo o tráfego ou só as redes do perfil, e quanto foi enviado e recebido. O Veil avisa quando o servidor para de responder e, com a proteção ligada, refaz o túnel sozinho. **Testar vazamento** confere se programas, IPv6 ou DNS escapam por fora.

**Como usar:** clique em **Importar .conf**, escolha o arquivo do seu provedor e depois **Conectar** (o Windows pede administrador). A chave fica cifrada pelo Windows. Com a VPN ligada, fechar a janela deixa o Veil na bandeja; para sair de vez, use **Sair e desligar a VPN**.

**Limites:** o Veil não fornece servidor. O DNS fica preso ao túnel quando o perfil cobre todo o tráfego. Nesses perfis, se a VPN cair, a internet fica fechada enquanto o Veil reconecta sozinho, ou até você liberar; a rede da casa continua funcionando, e reiniciar o PC sempre libera. Se não der para bloquear o IPv6, a VPN não liga.
</details>
<details>
<summary><b>7 · Rede</b> — DNS, Wi-Fi e ajustes com desfazer</summary>

<img src="docs/img/rede.webp" alt="Dados da rede atual e quatro ajustes com chave de ligar e desfazer" width="100%">

**O que mostra:** nome e tipo da rede, segurança, perfil, IP local, roteador, DNS, IPv6 e o estado do firewall (só leitura).

**Como usar:** são quatro chaves, e desligar a chave desfaz. O Windows pede administrador.

- **DNS criptografado:** passa a usar o DNS da Cloudflare nesta rede, com criptografia.
- **Bloquear LLMNR:** fecha uma busca de nomes usada para capturar senhas em redes compartilhadas.
- **Desligar a Área de Trabalho Remota:** não ligue se você acessa este PC de fora.
- **Tratar a rede como pública:** esconde o PC dos outros aparelhos; impressoras e pastas da rede podem sumir.
</details>
<details>
<summary><b>R · Histórico</b> — o que aconteceu e o que foi feito</summary>

<img src="docs/img/historico.webp" alt="Histórico com conexões, portas, logins e VPN em ordem de horário" width="100%">

**O que mostra:** conexões que pediram atenção, portas que abriram, redes conectadas, idas e vindas da VPN, perfis, programas encerrados e ajustes aplicados ou desfeitos. Fica só no seu PC, com até 2.000 eventos.

**Como usar:** aperte `R`. A linha do tempo ao lado das outras telas filtra por **suspeitas** ou **atenção**.
</details>
<details>
<summary><b>⚙ Configurações</b> — avisos, VPN, histórico, aparência e atualização</summary>

<img src="docs/img/configuracoes.webp" alt="Configurações em seis abas: Geral, Aparência, Avisos, VPN, Privacidade e Sobre" width="100%">

**O que mostra:** seis abas. **Geral** (iniciar com o Windows, o que acontece ao fechar, primeira tela, abertura), **Aparência** (tema, animações, globo), **Avisos** (avisos do Windows e programas de confiança), **VPN** (proteção contra queda, ligar ao abrir, teste de vazamento), **Privacidade** (prazo, exportar e apagar a linha do tempo) e **Sobre** (atualização).

**Como usar:** aperte `,` ou o ⚙ da barra. Os menus aparecem com `Alt` (importar perfil, enviar feedback, novidades) e `F11` põe em tela cheia.
</details>
<details>
<summary><b>Abertura e tema claro</b> — como o Veil começa e a versão em papel e tinta</summary>

<img src="docs/img/abertura.webp" alt="Abertura com o selo KITSURA e o console mostrando cada etapa do carregamento" width="100%">

A abertura mostra as etapas reais do carregamento e leva cerca de 6 segundos. Um clique ou `Esc` pula; em Configurações dá para encurtar ou desligar.

<img src="docs/img/claro.webp" alt="A Vigília no tema claro" width="100%">

A tecla `T` troca entre o tema escuro e o claro.
</details>

## O que esperar

| O que faz | O que não faz |
|---|---|
| Mostra sinais e explica cada um | Afirmar que houve invasão sem prova |
| Pede administrador só para VPN, logins e ajustes | Trocar seu antivírus ou mexer no firewall do Windows |
| Consulta serviços externos quando você clica | Fornecer servidor de VPN: o perfil é do seu provedor |

Limites conhecidos: a proteção contra queda e a reconexão automática só valem para perfis que cobrem todo o tráfego. Se não der para bloquear o IPv6, a VPN não liga.

## Instalar

1. Baixe `KitsuraVeil-Setup-v0.3.1.exe` na [última Release](https://github.com/yStaruck/kitsura-veil/releases/latest).
2. O instalador ainda não tem assinatura digital, então o SmartScreen pode avisar. Confira o código abaixo com o arquivo `.sha256` da Release antes de continuar.

```powershell
(Get-FileHash .\KitsuraVeil-Setup-v0.3.1.exe -Algorithm SHA256).Hash
```

<img src="docs/img/instalador.webp" alt="Instalador do Kitsura Veil, com instalação rápida ou avançada" width="100%">

Requisitos: Windows 10 ou 11 de 64 bits e Microsoft WebView2, que o instalador baixa se faltar.

## Perguntas frequentes

<details>
<summary><b>Por que o SmartScreen avisa?</b></summary>

O instalador ainda não tem assinatura digital. O aviso não diz o que há no arquivo. Compare o SHA-256 (acima) com o `.sha256` da mesma Release antes de continuar; se for diferente, não abra.
</details>
<details>
<summary><b>Precisa de administrador?</b></summary>

Para olhar conexões, portas e rede, não. O Windows pede administrador para ligar a VPN, ler as tentativas de login e aplicar os ajustes de rede.
</details>
<details>
<summary><b>O que sai do meu PC?</b></summary>

Só o que você pede: a consulta de IP, a de senha vazada, o tráfego da VPN, o DNS criptografado se você ligar e o download do Guard. Detalhes na [Política de Privacidade](PRIVACIDADE.md).
</details>
<details>
<summary><b>Substitui o antivírus ou o firewall?</b></summary>

Não. O Veil mostra o que acontece na rede. Ele não examina arquivos em busca de vírus nem muda as regras do firewall.
</details>
<details>
<summary><b>A VPN já vem com servidor?</b></summary>

Não. Você importa o arquivo `.conf` do seu provedor ou do seu próprio servidor WireGuard.
</details>
<details>
<summary><b>Como desinstalar?</b></summary>

Em **Configurações › Aplicativos** do Windows, procure por *Kitsura Veil*. O desinstalador oferece apagar o histórico e os perfis salvos.
</details>

## A família

O [Kitsura Guard](https://github.com/yStaruck/kitsura-guard) cuida de limpeza, proteção e desempenho. Cada um tem um atalho para o outro no menu.

[Novidades](CHANGELOG.md) · [Privacidade](PRIVACIDADE.md) · [Segurança](SECURITY.md) · [Contrato de uso](EULA.md)

<sub>WireGuard é marca registrada de Jason A. Donenfeld. O Kitsura Veil não é afiliado nem endossado pelo projeto WireGuard.</sub>
