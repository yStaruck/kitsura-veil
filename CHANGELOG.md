# Novidades

## 0.3.1

- **Configurações completas:** avisos do Windows, o que acontece ao fechar a janela, primeira tela, animações, programas de confiança, prazo e exportação do histórico.
- **Teste de vazamento da VPN:** confere se programas, IPv6 ou DNS escapam por fora.
- **VPN que se reconecta sozinha**, com a internet fechada até o servidor voltar.
- **Atualizar pelo aplicativo** e **iniciar com o Windows**, os dois só se você quiser.
- **Instalador novo**, com a arte da família Kitsura em azul.
- **Abertura redesenhada** e botões da janela alinhados.
- **O globo gira devagar o tempo todo**, mesmo com as animações do Windows desligadas. Dá para parar em Configurações, Aparência.

## 0.3.0

- **Proteção contra queda da VPN:** se a VPN cair, a internet fica fechada até você reconectar ou liberar, e a rede da casa continua funcionando. Vem ligada nos perfis que cobrem todo o tráfego. Reiniciar o PC sempre libera.
- **Globo 3D** feito de comandos, com as letras subindo na vertical. Em Vigília, Exposição e VPN dá para girar e aproximar.
- **Invasores** diz em linguagem simples se alguém entrou ou tentou entrar, de onde veio e o que fazer.
- **Linha do tempo** separada por dia, com cor e símbolo por assunto.
- **Visual** com painéis de vidro e o mesmo acabamento do Kitsura Guard.

## 0.2.1

- **Segurança da VPN:** se o bloqueio de IPv6 não puder ser aplicado, a VPN não liga. Na 0.2.0, uma demora do Windows podia deixar o IPv6 sair por fora. Atualize se você usa a VPN.

## 0.2.0

- **Abertura** no estilo do Guard, com as etapas reais do carregamento. Dá para encurtar ou desligar.
- **Janela** igual à do Guard: barra própria, menus com Alt, tela cheia com F11 e posição lembrada.
- **VPN:** aviso quando o servidor para de responder.
- **DNS criptografado** agora cobre também o IPv6.
- **Importar perfil** abre direto em Downloads.
- **Correções** em desfazer rede pública, na origem dos logins recusados e em alguns perfis WireGuard.

## 0.1.0

Primeira versão.

- **Vigília:** o mapa de quais programas falam com quais destinos.
- **Conexões e portas:** programa, assinatura, pasta, IP, destino e o motivo de cada aviso.
- **Invasores:** tentativas de login vindas da rede nos últimos 30 dias, pelo registro do Windows.
- **Exposição:** IP público e consulta de senha vazada, somente com clique.
- **VPN WireGuard** com o seu arquivo `.conf`, chave cifrada pelo Windows e DNS preso ao túnel.
- **Rede:** quatro ajustes com desfazer.
- **Kitsura Guard** a um clique, com SHA-256 conferido.
