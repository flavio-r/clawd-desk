# 🤖 ClawdDesk

**Transforme um celular (ou tablet) antigo em um monitor de mesa sempre ligado para o
[Claude Code](https://docs.claude.com/en/docs/claude-code).** Veja em tempo real o que cada sessão
está fazendo, seus limites de uso, quanto tempo o Claude trabalhou em cada projeto, e **aprove ou
negue pedidos de permissão direto pelo celular**.

Dois jeitos de usar, com o mesmo código aberto:
- **No seu PC** (o padrão): tudo pela sua rede Wi-Fi, sem nuvem e sem cadastro.
- **Num servidor online, com login e senha:** você instala o ClawdDesk numa VPS (com Docker, em
  poucos comandos), liga seus PCs a ele e acompanha de qualquer lugar, até pelo 4G.
  Veja [Instalar num servidor](#instalar-num-servidor-online-com-login).

![Demonstração do ClawdDesk: o robô trabalhando, um pedido de permissão aprovado pelo celular, uma pergunta com confete e a troca para o tema claro](docs/demo.gif)

> Projeto independente e não oficial, sem vínculo com a Anthropic. "Claude" e "Claude Code" são
> marcas da Anthropic. Imagens deste README geradas com o modo de simulação (dados fictícios).

---

## 🚀 Comece aqui (passo a passo)

Não precisa saber programar. São 5 passos e leva uns 5 minutos.

### Passo 1 — Instale o Node.js (só na primeira vez)

1. Abra **[nodejs.org](https://nodejs.org)** e baixe a versão **LTS** (o botão verde).
2. Abra o arquivo baixado e instale, só clicando em *Continuar/Avançar*.

> Você também precisa do **Claude Code** instalado e já usado pelo menos uma vez neste computador
> (no terminal ou no app do Claude).

### Passo 2 — Baixe o ClawdDesk

1. No topo desta página, clique no botão verde **`<> Code`** → **Download ZIP**.
2. Descompacte o arquivo (dois cliques nele) e coloque a pasta **`clawd-desk-main`** onde quiser,
   por exemplo em *Documentos*.

<sub>Quem usa git pode, em vez disso: `git clone https://github.com/flavio-r/clawd-desk.git`</sub>

### Passo 3 — Abra o ClawdDesk

Dentro da pasta, dê **dois cliques** no arquivo do seu sistema:

| Sistema | Arquivo | Se aparecer um aviso de segurança na primeira vez |
|---|---|---|
| **Mac** | `ClawdDesk.command` | Clique com o **botão direito** no arquivo → **Abrir** → **Abrir** |
| **Windows** | `ClawdDesk.bat` | Clique em **Mais informações** → **Executar assim mesmo** |
| **Linux** | — | Abra um terminal na pasta e rode `npm run setup` |

<sub>Testado no macOS. No Windows e no Linux deve funcionar do mesmo jeito; se algo der errado, abra uma [issue](https://github.com/flavio-r/clawd-desk/issues).</sub>

Vai abrir uma janela com um **assistente** que faz tudo sozinho:

```
  🤖 Bem-vindo ao ClawdDesk!
  Vou preparar tudo em 4 passos. Leva cerca de 1 minuto.

[1/4] Verificando o computador
  ✔ Node.js 22.11.0
  ✔ Claude Code encontrado
  ✔ Dependências instaladas

[2/4] Conectando ao Claude Code
  Para saber o que o Claude Code está fazendo, o ClawdDesk adiciona hooks às
  configurações dele. Antes, faço um backup do arquivo.
  Posso conectar ao Claude Code? (S/n)          ← aperte Enter

[3/4] Iniciando o monitor
[4/4] Conectando o celular
  No celular:  http://192.168.0.10:3456
  [QR Code]
  📱 Agora no celular: …
```

Quando ele perguntar **"Posso conectar ao Claude Code?"**, aperte **Enter** (sim). Ele faz um backup
das configurações do Claude Code antes de mexer, e tudo pode ser desfeito depois.

> **Deixe essa janela aberta** enquanto quiser usar o monitor: fechar a janela desliga o ClawdDesk.
> No Mac, se aparecer *"Deseja que o node aceite conexões de entrada?"*, clique em **Permitir**.

### Passo 4 — Conecte o celular

1. Deixe o celular no **mesmo Wi-Fi** do computador.
2. Abra a **câmera** do celular e aponte para o **QR Code** que apareceu na janela
   (ou digite no navegador do celular o endereço `http://…:3456` mostrado logo acima dele).
3. Toque em **"Toque para ativar modo mesa"**.

Pronto! 🎉 Reinicie as sessões do Claude Code que já estavam abertas e use normalmente: o celular
mostra tudo em tempo real. Para ver as animações sem gastar nada, toque em **🧪 → Demo automático**.

### Passo 5 — (Opcional) Aprovar pedidos pelo celular

No celular, toque em **🧪 → Parear / gerenciar** e digite o **código de 6 números** que aparece na
janela do computador. A partir daí, quando o Claude pedir permissão, o celular mostra **Permitir** e
**Negar**.

### Da próxima vez

É só dar **dois cliques no mesmo arquivo** (ou rodar `npm start` na pasta). O celular reconecta
sozinho — se ele estiver com a página aberta, nem precisa fazer nada.

---

## Sumário

- [Comece aqui (passo a passo)](#-comece-aqui-passo-a-passo)
- [Recursos](#recursos)
- [Como funciona](#como-funciona)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Conectar o celular](#conectar-o-celular)
- [Aprovar pedidos pelo celular](#aprovar-pedidos-pelo-celular)
- [Outros computadores](#outros-computadores)
- [Instalar num servidor (online, com login)](#instalar-num-servidor-online-com-login)
- [Login no modo local (opcional)](#login-no-modo-local-opcional)
- [Comandos](#comandos)
- [De onde vêm os números](#de-onde-vêm-os-números)
- [Configuração](#configuração)
- [Segurança e privacidade](#segurança-e-privacidade)
- [Desinstalar](#desinstalar)
- [Problemas comuns](#problemas-comuns)
- [Estrutura do projeto](#estrutura-do-projeto)

---

## Recursos

### Estado de cada sessão, em tempo real
Um robô pixel-art dentro de um anel luminoso mostra o estado da sessão mais urgente — **pronto**,
**trabalhando** (com a ferramenta e o arquivo atuais), **precisa de você** ou **concluído** — e um
histórico dos últimos passos. O anel mostra o uso de contexto. Cada projeto tem sua **cor fixa**:
o robô veste a cor do projeto em destaque.

### Todas as sessões abertas
Um cartão por sessão do Claude Code: projeto, título, estado, ferramenta atual, **git** (branch, PR,
arquivos e linhas alteradas), **tempo trabalhado** hoje e no total do projeto, contexto, custo
equivalente em **dólar e em reais** e modelo.

### 🖥 ☁ Outros computadores e sessões da web
Além das sessões deste PC, a tela mostra:
- **☁ WEB:** sessões do Claude Code na nuvem (claude.ai/code, app do celular), lidas pela sua conta.
- **📡 OUTRO PC:** sessões de outros computadores com o **Controle Remoto** ligado.
- **🖥 NOME-DO-PC:** sessões de outro computador que também roda o ClawdDesk ligado a este
  ([modo satélite](#outros-computadores)), com todos os detalhes. Dá para **aprovar pedidos** dele
  pelo mesmo celular.

Cada cartão mostra uma etiqueta com a origem. A mesma sessão nunca aparece duas vezes, mesmo com o
Controle Remoto ligado.

No rodapé do painel, uma linha mostra **de onde o monitor está lendo** e quantas sessões vieram de
cada lugar: `🖥 ESTE PC 2 · 🖥 NOTEBOOK 1 · ☁️ WEB 1`. Quando não há outro PC ligado, ou quando as
sessões da web são todas antigas, a linha diz isso. Toque nela para ver como ligar outro computador.

<img src="docs/screenshots/sessoes-origem.png" alt="Painel de sessões com uma sessão deste PC, uma do Notebook (modo satélite) e uma da web, e o rodapé com a contagem de cada origem" width="620">

### 🌐 Online, com usuário e senha
Instale o ClawdDesk num servidor seu, ligue os PCs a ele e acompanhe de qualquer lugar. A tela pede
login, tudo vai por HTTPS e o login do Claude nunca sai dos PCs.
[Como instalar](#instalar-num-servidor-online-com-login).

### Limites de uso da sua conta
Janela de 5 horas, limite **semanal**, limites **por modelo** (ex.: Fable "até 50% da semana") e uma
mensagem de **ritmo**: se você vai chegar ao reset com folga ou se algum limite pode acabar antes.

### ✋ Aprovar ou negar pelo celular
Quando o Claude pede permissão (rodar um comando, editar um arquivo…), o aviso aparece com
**Permitir** e **Negar**. O pedido continua aparecendo no PC ao mesmo tempo — vale a primeira resposta.

![Pedido de permissão com os botões Permitir e Negar](docs/screenshots/horizontal-permissao.png)

### ❓ Perguntas esperando você
Quando uma resposta termina com uma pergunta, ela aparece no celular com as opções, para você saber
o que o Claude está esperando.

![Pergunta aguardando resposta, com as opções](docs/screenshots/horizontal-pergunta.png)

### 🚨 Alertas de limite
Barras ficam âmbar a partir de 60% e vermelhas pulsantes a partir de 80%; o robô "sua" e um tom de
aviso toca em 80% e em 95%. Com tudo parado, o celular mostra a **linha do tempo do dia**: quando o
Claude trabalhou em cada projeto.

![Alerta de limite em 95% e linha do tempo do dia](docs/screenshots/horizontal-limite.png)

### Celular na vertical e tablet
O layout se reorganiza ao girar a tela. Em tablets (ou no navegador do PC) a tela ganha colunas.

| Celular na vertical | Tablet na horizontal |
|---|---|
| <img src="docs/screenshots/vertical.png" alt="Celular na vertical" width="300"> | <img src="docs/screenshots/tablet-horizontal.png" alt="Tablet na horizontal" width="560"> |

<details>
<summary>Tablet na vertical</summary>

<img src="docs/screenshots/tablet-vertical.png" alt="Tablet na vertical" width="480">
</details>

### 🌗 Tema escuro e tema claro
O tema **escuro** (padrão) usa preto puro: em telas OLED gasta menos bateria e não marca a tela. O
tema **claro** fica melhor em telas LCD e em ambientes bem iluminados. Toque no **🌙** da barra
superior para alternar entre **escuro → claro → automático** (segue o modo claro/escuro do celular).
A escolha fica salva no aparelho.

| Tema claro na horizontal | Tema claro na vertical |
|---|---|
| <img src="docs/screenshots/claro-horizontal.png" alt="Tema claro com o celular na horizontal" width="560"> | <img src="docs/screenshots/claro-vertical.png" alt="Tema claro com o celular na vertical" width="260"> |

### E mais
- 🔔 Avisos com som (sintetizado, sem arquivos de áudio) e vibração para **todas** as sessões:
  concluiu, aguardando resposta, erro.
- 💡 Tela sempre ligada (Wake Lock + fallback para HTTP), proteção anti burn-in para OLED.
- 🔄 Atualização automática: ao atualizar o ClawdDesk, o celular recarrega sozinho.
- 🧪 Modo **simulação** para testar todas as telas, sons e alertas sem gastar tokens.

![Painel de simulação](docs/screenshots/painel-simulacao.png)

---

## Como funciona

```
 Claude Code (terminal ou app)                 PC                           Celular / tablet
 ─────────────────────────────    ┌──────────────────────────────┐    ┌────────────────────────┐
  hooks (eventos)  ──────────────▶│  ClawdDesk (Node.js, :3456)  │    │  página web (PWA)      │
  statusLine (contexto, limites) ▶│  · estado das sessões        │◀══▶│  WebSocket em tempo    │
  logs ~/.claude/projects ───────▶│  · limites, tempo, git, custo│    │  real pela rede Wi-Fi  │
  API do Claude.ai (uso, sessões)▶│  · aprovações pelo celular   │    └────────────────────────┘
  outros PCs (modo satélite) ════▶│  · sessões da web e outros PC│
                                  └──────────────────────────────┘
```

1. O `npm run setup-hooks` registra **hooks** no `~/.claude/settings.json`. A cada evento (pedido,
   ferramenta, permissão, conclusão…) o Claude Code chama um script do ClawdDesk, que avisa o servidor.
2. O servidor junta isso com os **logs locais** do Claude Code, o **git** de cada pasta e os
   **limites da conta**, e transmite tudo por **WebSocket** para a página aberta no celular.
3. A página é um PWA em HTML/CSS/JS puro, servido pelo próprio servidor — nada é instalado no celular
   além do navegador.

---

## Requisitos

- **Node.js 18.17+** no PC onde o Claude Code roda (testado no **macOS**; Linux deve funcionar; no
  Windows os hooks são instalados no formato adequado, mas o `npm run restart` não está disponível).
- **Claude Code** 2.x (os hooks `PermissionRequest` e o `rate_limits` do statusLine vêm das versões
  recentes). Funciona com o Claude Code no terminal e no app desktop do Claude.
- Um **celular ou tablet** com navegador moderno (testado com Chrome no Android) na **mesma rede Wi-Fi**.
- Para os limites oficiais de 5h/semana: login no Claude Code com uma conta **Pro, Max** (ou plano
  com limites). Contas por API key mostram custo e tokens, mas não esses limites.
- Opcional, para o [servidor online](#instalar-num-servidor-online-com-login): um servidor com
  Docker (ou Node.js 18.17+) e um domínio.

---

## Instalação

> O jeito mais fácil é o [passo a passo acima](#-comece-aqui-passo-a-passo) (dois cliques no
> `ClawdDesk.command` / `ClawdDesk.bat`, ou `npm run setup`). Abaixo, o caminho manual pelo terminal.

```bash
git clone https://github.com/flavio-r/clawd-desk.git
```

```bash
cd clawd-desk
```

```bash
npm install
```

```bash
npm run setup-hooks
```

```bash
npm start
```

Depois do `setup-hooks`, **reinicie as sessões abertas do Claude Code** para elas carregarem os hooks.

O `npm start` mostra no terminal:

```
  🤖 ClawdDesk — monitor de mesa para o Claude Code

  No PC:       http://localhost:3456
  No celular:  http://192.168.0.10:3456  (en0)
  [QR Code]
  ✅ Hooks do Claude Code instalados em ~/.claude/settings.json
  🔐 Código para parear o celular ou outro PC: 482 913
```

### O que o `setup-hooks` faz no seu `settings.json`

- Faz **backup** antes (`settings.json.clawddesk-backup-AAAAMMDD-HHMMSS`) e aborta se o JSON for inválido.
- Adiciona só as entradas do ClawdDesk; seus outros hooks continuam intactos; rodar de novo não duplica.
- Os hooks de eventos são **assíncronos** (não deixam o Claude mais lento). O de `PermissionRequest`
  espera a resposta do celular pareado — e, se não houver celular pareado e conectado, sai na hora.
- Se você já tinha um `statusLine`, ele é **preservado e encadeado** (continua aparecendo no terminal).
- `npm run remove-hooks` desfaz tudo e restaura o seu `statusLine` original.

---

## Conectar o celular

1. No celular (mesmo Wi-Fi), abra o endereço mostrado pelo `npm start` ou escaneie o **QR Code**.
   Na primeira vez, o macOS pode pedir para o `node` aceitar conexões de entrada — clique em **Permitir**.
2. Toque em **"Toque para ativar modo mesa"**: liga a tela sempre acesa, libera os sons e entra em
   tela cheia.
3. Deixe o celular de pé na mesa, na horizontal ou na vertical.

**Botões da barra superior:**

| Botão | O que faz |
|---|---|
| 💡 / 💤 | Tela sempre ligada. 💡 = ativa; 💤 = a tela pode apagar (toque para ativar) |
| 🌙 / ☀️ / 🌓 | Tema escuro, claro ou automático (segue o celular) |
| 🧪 | Simulação de estados e pareamento para aprovar pelo celular |
| 🔊 / 🔇 | Som ligado ou mudo (a barrinha ao lado ajusta o volume; some na vertical) |
| ⛶ | Tela cheia |

**Para um aparelho dedicado**, vale também ligar *Opções do desenvolvedor → Permanecer ativo* (a tela
não apaga enquanto carrega) e tirar o Chrome da otimização de bateria.

**Instalar como app (opcional):** o Chrome só oferece "Instalar app" em HTTPS ou `localhost`. Pelo
Wi-Fi, abra `chrome://flags/#unsafely-treat-insecure-origin-as-secure`, adicione `http://SEU-IP:3456`,
reinicie o Chrome e use ⋮ → *Instalar app*. Pelo cabo USB: `adb reverse tcp:3456 tcp:3456` e abra
`http://localhost:3456`.

**TV ou monitor sem toque:** abra `http://SEU-IP:3456/?kiosk` — pula a tela de ativação e já mantém
a tela ligada (o som precisa de um clique/toque). Para fixar um tema pela URL, acrescente
`&tema=claro` (ou `escuro`, `auto`), por exemplo `http://SEU-IP:3456/?kiosk&tema=claro`.

---

## Aprovar pedidos pelo celular

1. **Pareie o celular (uma vez):** toque em 🧪 → *Parear / gerenciar* e digite o código de 6 números
   que aparece no terminal do `npm start` (ou na página aberta no próprio PC).

   ![Janela de pareamento](docs/screenshots/pareamento.png)

2. Pronto: os próximos pedidos chegam com **Permitir** / **Negar** e uma contagem regressiva.

Detalhes:
- O pedido continua aparecendo no PC: vale a primeira resposta. Se ninguém responder no celular em
  ~110 s, ele fica só no PC.
- Só aparelhos pareados conseguem responder (o token fica guardado só como hash em `data/paired.json`).
- **Perguntas com opções** são mostradas no celular, mas respondidas no PC.
- No **auto mode** do Claude Code quase nada pede permissão (o próprio Claude aprova); quando pede, a
  aprovação pelo celular funciona. Em alguns casos especiais o Claude Code recusa aprovações vindas de
  hooks — aí basta responder no PC.
- Desparear: 🧪 → *Parear / gerenciar* → *Desparear este aparelho*. Para revogar todos, apague
  `data/paired.json` e rode `npm run restart`.

---

## Outros computadores

Usa o Claude Code em mais de um computador? Deixe tudo na mesma tela:

- **Sessões na web (claude.ai/code) e de PCs com Controle Remoto:** aparecem sozinhas, sem
  configurar nada. Só é preciso o Claude Code do terminal estar logado neste PC (`claude auth login`).
  Mostra as sessões com atividade nas últimas 12 horas, mais as que estão trabalhando ou esperando
  você.
- **Outro computador com todos os detalhes (modo satélite):** instale o ClawdDesk nele também (o
  mesmo [passo a passo](#-comece-aqui-passo-a-passo)) e ligue-o a este:

  1. No computador **principal** (o do celular), veja no terminal o endereço ("No celular:
     `http://…`") e o **código de pareamento**.
  2. No **outro** computador (não no principal), na pasta do ClawdDesk:
     ```bash
     npm run link -- 192.168.0.10 123456
     ```
     (troque pelo endereço e pelo código do principal; sem os dois, o comando pergunta)
  3. Reinicie o ClawdDesk do outro computador (`npm run restart`).

  As sessões dele aparecem no principal com a etiqueta 🖥 e o nome do computador, entram na linha
  do tempo (o mesmo projeto nos dois PCs vira uma linha só) e os pedidos de permissão dele podem ser
  aprovados pelo celular. Se o outro PC desligar, as sessões dele ficam marcadas como desconectadas
  e somem em 2 minutos. Para desfazer: `npm run unlink` no outro computador.

  O nome mostrado é o do computador; para trocar: `CLAWDDESK_NAME="Notebook" npm start`.
- **Outro computador em outra rede** (por exemplo, no escritório): o modo satélite precisa alcançar o
  principal, e o endereço `192.168.…` só existe dentro da sua rede. Há dois caminhos:
  - **Controle Remoto**, sem instalar nada: no Claude Code do outro PC, rode `/remote-control` dentro
    da sessão (no app desktop, ligue o Controle Remoto da sessão). Ela aparece aqui como
    📡 OUTRO PC, com estado, resumo, contexto e custo, mas sem aprovação pelo celular.
  - **Tailscale**, com todos os detalhes: instale o [Tailscale](https://tailscale.com/download) nos
    dois computadores, com a mesma conta. Ele cria uma rede privada só entre os seus aparelhos. No
    `npm run link`, use o endereço do principal no Tailscale (começa com `100.`).
  - **ClawdDesk online**, com todos os detalhes e acesso de qualquer lugar: um servidor com login e
    HTTPS, ao qual cada PC se liga. Veja [Instalar num servidor](#instalar-num-servidor-online-com-login).

  Não abra o ClawdDesk do seu PC para a internet com ngrok, Cloudflare Tunnel ou redirecionamento
  de porta no roteador: sem usuário criado, a tela não pede senha (veja
  [Segurança e privacidade](#segurança-e-privacidade)). Para acessar pela internet, use o servidor.

O rodapé do painel de sessões mostra o que está ligado: este PC, cada outro PC e a web.

> Conversas comuns no claude.ai ou no app (fora do Claude Code) não são sessões de código e não
> aparecem na lista, mas contam nos limites de uso.

---

## Instalar num servidor (online, com login)

Para acompanhar de qualquer lugar (4G, outro escritório) ou juntar os PCs de uma equipe numa tela
só, instale o ClawdDesk num servidor. Ele fica protegido por **usuário e senha**, com **HTTPS**.

```
 PC 1: Claude Code + ClawdDesk ──┐                                    ┌── celular (login)
 PC 2: Claude Code + ClawdDesk ──┼──▶ https://clawd.seusite.com.br ◀──┼── navegador (login)
 PC 3: Claude Code + ClawdDesk ──┘    (ClawdDesk em modo servidor)    └── tablet na mesa (login)
```

- Cada PC continua rodando o ClawdDesk dele (`npm start`), que lê o Claude Code local e envia as
  sessões, os limites e os pedidos de aprovação para o servidor, só por conexão de saída (HTTPS).
- O servidor **não lê nada do Claude Code** e **nunca recebe o login nem os tokens do Claude**: só
  o que os PCs ligados mandam. Para entrar na tela, só com usuário e senha criados por você.
- Quem estiver logado pode **aprovar pedidos** pelo celular, sem pareamento.

<img src="docs/screenshots/login.png" alt="Tela de login do ClawdDesk online, com usuário e senha" width="260">
<img src="docs/screenshots/conta-pcs.png" alt="Painel 👤 com o comando para ligar um PC e a lista de PCs ligados, um conectado e outro desconectado" width="520">

### Com Docker (recomendado)

Você precisa de um servidor com **Docker** (qualquer VPS pequena serve), um **domínio** apontado
para o IP dele (registro A) e as portas **80 e 443** livres. O [Caddy](https://caddyserver.com) vai
junto e pega o certificado HTTPS sozinho.

1. No servidor, baixe o projeto e crie o arquivo de configuração:
   ```bash
   git clone https://github.com/flavio-r/clawd-desk.git
   ```
   ```bash
   cd clawd-desk && cp .env.example .env
   ```
2. Edite o `.env`: o `DOMAIN` (ex.: `clawd.seusite.com.br`), o `CLAWDDESK_ADMIN_USER` e uma
   `CLAWDDESK_ADMIN_PASSWORD` forte (mínimo de 8 caracteres).
3. Suba:
   ```bash
   docker compose up -d
   ```
4. Abra `https://SEU_DOMINIO` e entre com o usuário e a senha do `.env`.
5. Toque em **👤 → Conectar um PC → Gerar código**. Aparece um comando como este; rode-o em cada PC
   onde você usa o Claude Code (com o ClawdDesk já instalado pelo
   [passo a passo](#-comece-aqui-passo-a-passo)):
   ```bash
   npm run link -- https://clawd.seusite.com.br 123456
   ```
   Depois, `npm run restart` (ou `npm start`) nesse PC. O código vale **10 minutos** e **uma vez**.

No mesmo painel 👤 ficam os PCs ligados: dá para **remover** um (ele perde o acesso na hora) e
**sair** deste aparelho.

**Usuários** (o login vale até 90 dias sem uso; trocar a senha ou remover o usuário derruba os
aparelhos dele na hora):
```bash
docker compose exec clawddesk node scripts/user.js add NOME
```
Troque `add` por `passwd` (nova senha), `remove` ou `list`.

**Atualizar:** `git pull && docker compose up -d --build`. Os usuários e os PCs ligados ficam no
volume `clawddesk-data`, que é o que vale guardar de backup.

### Sem Docker

Com Node.js 18.17+ no servidor:

```bash
npm ci --omit=dev
```
```bash
npm run user -- add NOME
```
```bash
npm run server
```

Coloque na frente um proxy com HTTPS que repasse o WebSocket (`/ws`), como Caddy (veja
`deploy/Caddyfile`) ou nginx. O modo servidor já confia em 1 proxy (`CLAWDDESK_TRUST_PROXY=1`); se
expuser a porta direto, sem proxy, use `CLAWDDESK_TRUST_PROXY=0`. Não use HTTP puro na internet:
a senha passaria aberta.

### O que muda no modo servidor

- Os **limites** da conta vêm dos PCs ligados (vale a leitura oficial mais recente). Os gastos de
  hoje e da semana somam todos os PCs.
- As **sessões da web e do Controle Remoto** só aparecem na tela de um PC (o servidor não acessa a
  sua conta do Claude). Ligue o PC ao servidor para ver as sessões dele lá.
- Os hooks e o statusLine são do PC. No servidor essas rotas nem existem.

---

## Login no modo local (opcional)

Também dá para pedir senha no ClawdDesk do seu PC, por exemplo numa rede compartilhada:

```bash
npm run user -- add NOME
```

Depois, `npm run restart`. A tela passa a pedir usuário e senha (no próprio PC também), logado já
pode aprovar pedidos, e o código para ligar outros PCs é gerado em **👤 → Conectar um PC**. Para
voltar a como era, remova os usuários (`npm run user -- remove NOME`) e reinicie.

---

## Comandos

| Comando | O que faz |
|---|---|
| `npm run setup` | Assistente guiado: verifica tudo, conecta ao Claude Code (perguntando antes) e inicia o monitor. Pode rodar sempre |
| `npm start` | Sobe o servidor em `0.0.0.0:3456`, mostra IP, QR Code e código de pareamento |
| `npm run restart` | Encerra o ClawdDesk que estiver rodando (só ele) e sobe a versão atual |
| `npm run setup-hooks` | Instala/atualiza hooks e statusLine no `~/.claude/settings.json` (com backup) |
| `npm run remove-hooks` | Remove tudo e restaura seu statusLine original |
| `npm run link -- <endereço> <código>` | Liga este PC a um ClawdDesk principal ([modo satélite](#outros-computadores)) |
| `npm run unlink` | Desfaz o `link`: este PC para de enviar as sessões |
| `npm run user -- add NOME` | Cria um usuário com senha (liga o login). Também `passwd`, `remove` e `list` |
| `npm run server` | Sobe o ClawdDesk em [modo servidor](#instalar-num-servidor-online-com-login) (online, login obrigatório) |
| `npm run demo` | Demonstração automática de todos os estados (`npm run demo -- permission` para um só) |
| `npm run icons` | Regera os ícones do PWA a partir da arte do robô |

Opções do `setup-hooks`: `--dry-run`, `--minimal` (só os 5 eventos básicos), `--no-statusline`,
`--port N`, `--settings <arquivo>`.

### Eventos → estados

| Evento do Claude Code | Na tela |
|---|---|
| `UserPromptSubmit` | Trabalhando (pensando) |
| `PreToolUse` / `PostToolUse` | Trabalhando — ferramenta e arquivo (✏️ Editando app.ts, ⌨️ npm test…) |
| `PermissionRequest` / `Notification` | Precisa de você — aviso âmbar, bipe, vibração, Permitir/Negar |
| `AskUserQuestion` / pergunta no fim da resposta | Aguardando você — a pergunta e as opções |
| `Stop` | Concluído (volta para "pronto" após 12 s) |
| `StopFailure` | Parou com erro |
| `SessionStart` / `SessionEnd` | Sessão aparece / some |

---

## De onde vêm os números

| Informação | Fonte |
|---|---|
| **Limites 5h e semanal** | 1) `rate_limits` do **statusLine** (Claude Code no terminal) · 2) **API de uso do Claude.ai** (`/api/oauth/usage`, a mesma do `/usage`), com o token OAuth do Claude Code · 3) **estimativa** pelos logs locais, calibrada com a última leitura oficial |
| **Limites por modelo e ritmo** | API de uso (`limits`, `weekly_scoped_shares`); o ritmo é uma projeção do % usado em relação ao tempo da semana |
| **Contexto** | statusLine, ou a última resposta no transcript da sessão |
| **Tempo trabalhado** | Logs `~/.claude/projects`: soma de cada turno, do pedido até a última resposta (o tempo esperando você não conta; cada turno conta no máximo 4 h) |
| **Sessões abertas** | Hooks do Claude Code e as fichas que ele mantém em `~/.claude/sessions` (título, pasta, ocupada ou livre). Com isso, as sessões aparecem mesmo antes do primeiro evento |
| **Sessões da web e de outros PCs** | Lista de sessões da sua conta (`/v1/code/sessions`, a mesma que o Claude Code usa para "teleportar" sessões), com o token OAuth. Só leitura |
| **Git** | `git status` e `git diff` na pasta da sessão (só leitura); PR pelo registro `pr-link` dos logs |
| **Custo** | Tokens dos logs × preço público da API — é um **custo equivalente** (no Pro/Max você não paga por token). Em reais pela cotação do dia (AwesomeAPI; reserva open.er-api.com) |

**Sobre o token OAuth:** é lido do Keychain do macOS (`Claude Code-credentials`) ou de
`~/.claude/.credentials.json`, usado **só** para consultar `api.anthropic.com` e **nunca** enviado ao
celular. O ClawdDesk não mexe no token. Esse acesso vence a cada poucas horas, e só o Claude Code
do terminal o renova (o app desktop não). Por isso, quando ele vence, o ClawdDesk roda
`claude -p /usage`, que é um comando local: não chama o modelo nem gasta limite. Para mostrar o uso,
o próprio Claude Code renova o acesso, e o ClawdDesk volta a ler o número oficial. Isso roda numa
pasta temporária, sem salvar sessão e sem os hooks do ClawdDesk, no máximo uma vez a cada 10 min
(`CLAWDDESK_CLI_REFRESH=0` desliga).
Se não houver login no Claude Code do terminal (ou o login da conta tiver acabado, o que acontece a
cada algumas semanas), as barras seguem por estimativa **só com o uso deste computador**: a tela
mostra "SÓ ESTE PC" e explica como resolver (`claude auth login`). O endpoint de uso não é
documentado oficialmente e pode mudar.
Para desligar essa consulta: `CLAWDDESK_OAUTH=0 npm start`.

---

## Configuração

Variáveis de ambiente (ex.: `CLAWDDESK_PORT=3457 npm start`):

| Variável | Padrão | Uso |
|---|---|---|
| `CLAWDDESK_PORT` | `3456` | Porta do servidor (rode também `npm run setup-hooks -- --port N`) |
| `CLAWDDESK_MODE` | `local` | `server` para o [modo servidor](#instalar-num-servidor-online-com-login) (o mesmo que `npm run server`) |
| `CLAWDDESK_ADMIN_USER` / `CLAWDDESK_ADMIN_PASSWORD` | — | Cria esse usuário ao iniciar (ou atualiza a senha dele). Usado pelo Docker |
| `CLAWDDESK_LOGIN_DAYS` | `90` | Dias que o login dura sem uso (cada acesso renova) |
| `CLAWDDESK_PUBLIC_URL` | do navegador | Endereço público usado no comando "Conectar um PC" (ex.: `https://clawd.seusite.com.br`) |
| `CLAWDDESK_TRUST_PROXY` | `1` no servidor, `0` no PC | Quantos proxies na frente repassam o IP e o HTTPS (`X-Forwarded-*`) |
| `CLAWDDESK_HOST` | `0.0.0.0` | Interface em que o servidor escuta |
| `CLAWDDESK_OAUTH` | `1` | `0` desliga a consulta à API de uso do Claude.ai |
| `CLAWDDESK_OAUTH_POLL_S` | `120` | Intervalo da consulta de uso (mín. 60 s) |
| `CLAWDDESK_CLI_REFRESH` | `1` | `0` não pede ao `claude` para renovar o login vencido (`claude -p /usage`) |
| `CLAWDDESK_CLAUDE_BIN` | procura no PATH | Caminho do executável `claude`, se ele não estiver no PATH |
| `CLAWDDESK_USD_BRL` | cotação do dia | Fixa a cotação do dólar usada para mostrar custos em reais |
| `CLAWDDESK_EST_5H_USD` / `CLAWDDESK_EST_7D_USD` | — | Limites (em USD equivalentes) para a estimativa, em vez da calibração automática |
| `CLAWDDESK_CONTEXT_WINDOW` | auto | Força o tamanho da janela de contexto (tokens) |
| `CLAWDDESK_APPROVAL_WAIT_S` | `110` | Quanto tempo o celular pareado pode responder um pedido de permissão |
| `CLAWDDESK_APPROVAL_WAIT_DESKTOP_S` | `110` | O mesmo, para sessões do app desktop (`0` desliga) |
| `CLAWDDESK_WEB` | `1` | `0` não mostra as sessões da web e de outros PCs com Controle Remoto |
| `CLAWDDESK_WEB_RECENT_H` | `12` | Mostra as sessões da web com atividade nas últimas N horas |
| `CLAWDDESK_WEB_POLL_S` | `30` | Intervalo da consulta das sessões da web (mín. 15 s; 5 min com a tela fechada) |
| `CLAWDDESK_NAME` | nome do PC | Nome deste computador na tela do ClawdDesk principal (modo satélite) |
| `CLAWDDESK_DATA_DIR` | `./data` | Pasta dos dados locais (pareamento, vínculo, cores…) |
| `CLAWDDESK_QUIET` | `0` | `1` silencia o log do terminal |
| `CLAUDE_CONFIG_DIR` | `~/.claude` | Pasta de configuração do Claude Code |

---

## Segurança e privacidade

- Nenhum dado sai do seu computador, exceto: as consultas opcionais de uso e da lista de sessões em
  `api.anthropic.com`, a cotação do dólar (que só pede "USD-BRL") e, no modo satélite, as sessões
  enviadas ao ClawdDesk principal (pela rede local, ou por HTTPS até o seu servidor online).
- **O login do Claude nunca sai do PC.** O servidor online não recebe credenciais nem tokens do
  Claude, só o que os PCs mostram na tela (sessões, limites, pedidos de aprovação).
- **Login (servidor online ou login ligado no PC):** a senha fica guardada só como hash (scrypt) em
  `data/users.json`; o login é um cookie `HttpOnly`, `SameSite=Lax` e `Secure` no HTTPS, guardado só
  como hash. Depois de 10 senhas erradas em 15 minutos (por endereço ou por usuário), o login espera.
  Trocar a senha ou remover o usuário derruba os aparelhos dele na hora. Aprovar pedidos e mudar algo
  só vale vindo da própria página (outro site não consegue usar o seu login). A página não pode ser
  embutida em outro site.
- **Com login, o código para ligar PCs** é gerado na tela, vale 10 minutos e uma vez só, e deixa de
  valer depois de 10 tentativas erradas. Um PC removido no painel 👤 perde o acesso na hora.
- Um computador só entra no modo satélite com o código de pareamento do principal; o principal guarda
  só o hash do token (em `data/paired.json`) e o outro PC guarda o token em `data/hub.json`.
- `POST /api/event`, `/api/statusline` e `/api/permission/request` só aceitam chamadas do próprio PC.
- Sem login, responder pedidos de permissão exige pareamento (código de 6 dígitos, limite de
  tentativas). Com login, exige estar logado.
- **Sem usuário criado, o painel em `:3456` é visível para quem estiver na mesma rede** e mostra
  nomes de projetos, pedidos e arquivos. Use em uma rede confiável, ou ligue o
  [login no modo local](#login-no-modo-local-opcional). Para usar pela internet, use o
  [servidor online](#instalar-num-servidor-online-com-login) (com login e HTTPS) ou uma rede privada
  entre os seus aparelhos, como o Tailscale.
- Os dados locais (usuários, logins, pareamento, cores, calibração, cotação) ficam em `data/`, fora
  do git. O `.env` do servidor também fica fora do git.

---

## Desinstalar

```bash
npm run remove-hooks
```

Depois, apague a pasta do projeto. Seu `settings.json` volta ao que era (com backup ao lado).

---

## Problemas comuns

- **O celular não abre a página:** confirme o mesmo Wi-Fi, use o IP mostrado pelo `npm start` e libere
  o `node` no firewall do macOS (Ajustes → Rede → Firewall).
- **A tela não reage ao Claude:** rodou `npm run setup-hooks` e reiniciou o Claude Code? Sem hooks, a
  tela mostra "no PC: npm run setup-hooks".
- **Limites com "SÓ ESTE PC" (ou barras com "—"):** o ClawdDesk não conseguiu ler o uso da sua
  conta e está estimando só com os registros deste computador. Isso acontece quando o Claude Code
  do **terminal** não está logado. É comum para quem usa só o app desktop, porque ele faz o login
  por conta própria. Resolva com:
  ```bash
  claude auth login
  ```
  Em até 1 minuto, os limites passam a ser os oficiais da conta (outros computadores, app e web).
  Depois disso, o ClawdDesk renova o acesso sozinho pelo `claude`. Só o login da conta, que dura
  algumas semanas, precisa ser refeito com `claude auth login` quando acabar.
- **As sessões da web não aparecem:** elas usam o mesmo login dos limites (`claude auth login`, veja o
  item acima). Só aparecem as que tiveram atividade nas últimas 12 horas, ou que estão trabalhando ou
  esperando você (mude com `CLAWDDESK_WEB_RECENT_H=48 npm start`).
- **O outro computador não conecta (modo satélite):** os dois precisam estar no mesmo Wi-Fi, com o
  ClawdDesk aberto no principal. O terminal do outro PC diz se não conseguiu falar com o principal. Se
  o principal pedir para liberar o `node` no firewall, clique em **Permitir**. O código de pareamento
  muda quando o principal reinicia, mas um PC já ligado continua funcionando. Se o outro PC estiver
  em outra rede, veja [Outros computadores](#outros-computadores).
- **`npm run link` diz que o endereço é deste mesmo computador:** o comando foi rodado no principal.
  Ele roda no **outro** computador, aquele cujas sessões você quer ver no principal.
- **O PC não liga no servidor online:** use o endereço com `https://` e gere um código novo em
  **👤 → Conectar um PC** (ele vale 10 minutos e uma vez só). Depois do `npm run link`, o ClawdDesk do
  PC precisa estar rodando (`npm run restart` ou `npm start`). O terminal do PC diz se não conseguiu
  falar com o servidor.
- **Esqueci a senha:** no servidor, `docker compose exec clawddesk node scripts/user.js passwd NOME`
  (sem Docker ou no PC: `npm run user -- passwd NOME`). Ou troque a `CLAWDDESK_ADMIN_PASSWORD` do
  `.env` e rode `docker compose up -d`.
- **"Modo servidor sem nenhum usuário":** crie um com `npm run user -- add NOME` ou defina
  `CLAWDDESK_ADMIN_USER` e `CLAWDDESK_ADMIN_PASSWORD`.
- **"A porta 3456 já está em uso":** já há um ClawdDesk rodando — use `npm run restart`.
- **A tela apagou:** toque no 💤 da barra superior (vira 💡) e ligue "Permanecer ativo" nas opções do
  desenvolvedor.
- **Pedidos demorando a aparecer no app desktop com o celular pareado:** rode com
  `CLAWDDESK_APPROVAL_WAIT_DESKTOP_S=0`.

---

## Estrutura do projeto

```
server/    index.js (HTTP + WebSocket + QR) · state.js (sessões) · usage.js (limites, logs, tempo)
           auth.js (usuários e login) · approvals.js (aprovar pelo celular) · localsessions.js (sessões abertas neste PC)
           websessions.js (sessões da web) · satellite.js (outros computadores)
           git.js · colors.js · fx.js (cotação) · simulator.js
hooks/     clawddesk-hook.js (eventos) · clawddesk-permission.js (aprovações) · clawddesk-statusline.js
scripts/   setup.js (assistente) · setup-hooks.js · restart.js · link.js (modo satélite) · user.js (usuários) · demo.js · gen-icons.js
ClawdDesk.command / ClawdDesk.bat   atalhos de dois cliques (Mac / Windows)
Dockerfile · docker-compose.yml · .env.example · deploy/Caddyfile   servidor online (modo servidor + HTTPS)
public/    index.html · login.html · manifest.json · sw.js · css/ · js/ · fonts/ · icons/
docs/      demo.gif · screenshots/
data/      gerado em execução (fora do git)
```

---

## Licença

[MIT](LICENSE). As fontes em `public/fonts/` (Chakra Petch e JetBrains Mono) são distribuídas sob a
SIL Open Font License 1.1.
