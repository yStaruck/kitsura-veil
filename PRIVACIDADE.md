# Privacidade

O Kitsura Veil lê a rede do seu PC no próprio PC. Não tem conta, telemetria, anúncios nem servidor do projeto.

## O que fica no computador

| O quê | Onde | Observação |
|---|---|---|
| Linha do tempo | `%LOCALAPPDATA%\com.ystaruck.kitsuraveil\historico.db` | Até 2.000 eventos, pelo prazo que você escolher. Pode conter nomes de programas, IPs e o nome da rede. |
| Perfis de VPN | mesma pasta, em `perfis` | Cifrados pelo Windows (DPAPI) para o seu usuário. |
| Preferências e programas de confiança | mesma pasta, em `preferencias.json` | O caminho dos programas que você marcou como conhecidos. |
| Valor anterior dos ajustes | `HKLM\SOFTWARE\KitsuraVeil` | Usado pelo botão desfazer. |

O desinstalador oferece a opção de apagar esses dados do aplicativo.

## O que sai do computador, e só com clique

| Botão | Destino | O que é enviado |
|---|---|---|
| Consultar meu IP | Cloudflare | Uma requisição comum. A resposta traz o seu IP e o país. |
| Conferir senha | Have I Been Pwned | Os 5 primeiros caracteres do SHA-1 da senha. A senha não sai do PC e não é guardada. |
| Conectar VPN | O servidor do seu perfil | O tráfego que o perfil manda pelo túnel. |
| DNS cifrado | Cloudflare | Depois de ligado, os nomes dos sites que o Windows consulta. |
| Testar vazamento | Cloudflare, Google e o DNS da sua rede | Tentativas de conexão e uma consulta ao nome `example.com`. |
| Instalar o Guard | GitHub | O download do instalador. |
| Procurar atualização | GitHub | Uma requisição comum à página de versões e, se você aceitar, o download do instalador. |

Os serviços acima têm políticas próprias.
