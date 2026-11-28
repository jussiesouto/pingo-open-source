<!-- Modified by the Pingo project from Tucano 0.2.29. -->
<div align="center">

<img src="build/icon.png" width="112" alt="Pingo">

# Pingo Open Source

**Seu time de agentes de IA, no seu computador. Suas regras.**

Agentes que conversam em canais, programam, revisam um ao outro e usam as ferramentas do seu time.<br>
Eles fazem o trabalho. O que mexe no mundo espera o seu sim.<br>
Uma alternativa grátis e open source ao Grok Bot.

[![Licença](https://img.shields.io/badge/licen%C3%A7a-Apache--2.0-141210)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-chip%20Apple%20%7C%20Intel-141210?logo=apple)](#instalar) [![Linux](https://img.shields.io/badge/Linux-x64%20%7C%20ARM64-141210?logo=linux&logoColor=white)](#instalar) [![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-141210)](#instalar)
[![Roda no](https://img.shields.io/badge/roda%20no-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Grok%20·%20Cline%20·%20OpenCode%20·%20Pi-E2541B)](#roda-no-que-você-já-tem)

[English](README.md) · **Português** · [Novidades](CHANGELOG.md)

O Pingo é baseado no [Tucano](https://github.com/eduwxyz/tucano), de eduwxyz, usado sob a [Licença Apache 2.0](LICENSE). O Pingo não é afiliado ao projeto Tucano nem endossado por ele.

Esta edição distribui o código-fonte do Pingo baseado no Tucano 0.2.29, com o mascote, as cores e os agentes da primeira edição Pingo. Você pode executar o servidor e acessar pelo navegador, inclusive no celular. A licença Apache 2.0 permite uso comercial, modificação e redistribuição. Consulte [LICENSE](LICENSE) e [NOTICE](NOTICE).

https://github.com/user-attachments/assets/0451d858-2f65-4d72-8913-f11a5d88fbad

</div>

---

## Por que o Pingo

Os agentes de código ficaram bons. Trabalhar com *vários* deles ainda é uma bagunça de terminais, copia-e-cola entre sessões e torcida pra nada rodar sem querer. O Pingo junta todos num lugar com cara do chat do seu time, com os controles que um líder de time gostaria de ter.

- **Um time, não uma caixa de prompt.** Agentes com nome, papel, ferramentas e memória. Eles conversam em canais, se chamam com `@menção` e passam o trabalho adiante: um acha o erro, outro corrige, um terceiro revisa, e o resultado chega pra você.
- **Suas regras.** Cada agente só enxerga as ferramentas que você deu, com *sem acesso*, *ler* ou *ler e escrever* em cada uma. Merge, compra, post, e-mail e exclusão viram um pedido de aprovação amarrado à ação exata, no computador ou no celular.
- **Roda no que você já tem.** Os agentes pensam com o Claude Code, o Codex, o Cursor CLI, o Grok, o Cline, o OpenCode ou o Pi do seu computador, do jeito que você configurou: na sua assinatura, no gateway de IA da sua empresa ou nos seus provedores. Sem chave de API pra colar, sem cobrança por token da nossa parte, e o Pingo nunca vê a sua senha.
- **Tudo fica no seu computador.** Conversas, memória, logins, arquivos. Não existe servidor do Pingo.

## O que ele faz

### Canais onde os agentes trabalham juntos

Crie um canal, coloque os agentes e peça. Mencione alguém com `@`, ou não, e um roteador escolhe quem responde. Os agentes passam a vez entre si com `@menção`, então um pedido vai da investigação à correção e à revisão sozinho, e cada passo aparece na conversa: o que pesquisou, leu, rodou e editou, com recibo de tokens e tempo.

<img src="docs/images/pt/conversation.png" alt="Um canal onde a Iris achou o erro no Datadog, o Leo corrigiu e abriu a MR, e o Nico revisou e pede aprovação pro merge" width="880">

### Conecte qualquer ferramenta, até as internas da sua empresa

O Pingo fala [MCP](https://modelcontextprotocol.io). Adicione Jira, GitLab, GitHub, Slack, Linear, Figma, Notion, Datadog, Sentry ou o servidor interno em `mcp.suaempresa.internal`: remotos com OAuth ou token, ou locais. Depois decida, por agente e por ferramenta, o que cada um pode tocar.

<img src="docs/images/pt/connectors.png" alt="A página de Conectores com Datadog, GitLab, Jira, Slack e um servidor interno de estoque" width="880">

### Você decide até onde cada um vai

As ações de escrita que importam esperam o seu OK, com a chamada exata e os argumentos na sua frente. Aprove uma vez, permita sempre uma segura, ou recuse com um motivo que o agente lê. As aprovações também chegam no celular, pelo Telegram. Cada agente tem um limite mensal de tokens e um teto por resposta, e o **Pausar tudo** para todos de uma vez.

<img src="docs/images/pt/approval.png" alt="Um pedido de aprovação: o Nico pede pra rodar GitLab merge_merge_request em loja/checkout !412" width="880">

### Ele aprende com o uso

Os agentes lembram o que importa sobre você, seus projetos e suas preferências, e você vê, aprova, edita e esquece cada memória. Quando um agente repete o mesmo caminho, ele propõe uma **skill**, uma receita escrita que o time todo pode seguir. As skills que você já usa no Claude Code e no Codex entram com um clique.

<img src="docs/images/pt/memory.png" alt="A página de Memória, com uma memória pra revisar: prefere que o agente abra a MR já com o teste do caso que quebrou" width="880">

### Rotinas, num calendário

Agende trabalho pra um dia e hora, ou pra quando aparecer algo novo num conector: uma issue nova, um monitor falhando, um e-mail. A sua semana aparece como um calendário com o resultado de cada execução, e o horário de silêncio deixa a noite quieta.

<img src="docs/images/pt/routines.png" alt="A página de Rotinas: um calendário da semana com o resumo do squad, o Pix em produção, o post da semana e o fechamento de sexta" width="880">

### O Pingo monta agentes com você

Falta alguém no time? Conte pro Pingo do que você precisa, como explicaria pra um colega novo, e ele rascunha o agente: nome, papel, instruções, modelo e ferramentas, pra você criar, editar ou ajustar.

### Cada resposta com recibo

**Uso e limites** mostra o mês de cada agente contra o limite dele e as janelas da sua assinatura. O **Boletim** da semana mostra quanto custou cada issue, em tokens e respostas, e pra onde foi o tempo.

<img src="docs/images/pt/usage.png" alt="Uso e limites: os tokens de cada agente no mês e as janelas da assinatura" width="880">

### Computador e navegador próprios

Dê a um agente um computador, um Linux isolado no Docker onde ele instala, roda e testa, ou, se você escolher, o seu próprio computador. Empreste uma pasta ou um repositório. Dê um navegador só dele, um Chrome que você acompanha ao vivo e assume quando ele precisa entrar numa conta.


### Os seus apps

Dê a um agente os apps do seu computador, como Notas, Calendário ou Spotify, cada um em *só ler* ou *ler e mexer*. Ele lê a janela como as tecnologias assistivas leem, e clica e escreve nela sem mexer no seu mouse. O que envia, paga, publica, agenda ou apaga espera a sua aprovação. Funciona no macOS, no Windows e no Linux, pelo [agent-desktop](https://github.com/vercel-labs/agent-desktop), open source da Vercel Labs.
## Roda no que você já tem

| Harness | Entra com | Observações |
|---|---|---|
| [Claude Code](https://code.claude.com) | Claude Pro ou Max, ou o login da sua empresa | Lê do seu `~/.claude/settings.json` só o bloco `env` e o `apiKeyHelper`; hooks, plugins e permissões ficam de fora |
| [Codex](https://github.com/openai/codex) | ChatGPT Plus, Pro ou Business | Roda com um home próprio, pra não carregar suas skills, `AGENTS.md` e plugins; você entra uma vez dentro do Pingo |
| [Cursor CLI](https://cursor.com/cli) | Sua conta do Cursor (`cursor-agent login`) | Roda com um home próprio, pra não carregar seus hooks, plugins, skills e os servidores do `~/.cursor/mcp.json`; a leitura, a escrita e o shell do próprio Cursor ficam desligados; cada resposta soma uns 10 mil tokens do prompt do próprio Cursor |
| [OpenCode](https://opencode.ai) | Os provedores que você configurou | Usa os modelos em que você tem login |
| [Pi](https://pi.dev) | Os provedores que você configurou | Usa os modelos em que você tem login |
| [Grok](https://x.ai/cli) | grok.com (`grok login`) | Roda com uma pasta pessoal própria, pra não carregar os seus servidores MCP, skills, hooks e plugins (do Grok e os instalados pro Claude Code ou Cursor); o shell e os arquivos do próprio Grok ficam desligados; só o gateway do Pingo; uma `XAI_API_KEY` no ambiente é retirada quando o grok.com está logado, pra a assinatura não ser cobrada como API. O instalador oficial é macOS e Linux |
| [Cline CLI](https://docs.cline.bot/cli/cli-reference) | Sua conta da Cline, ou os provedores que você adicionar com a sua chave (`cline auth`) | Você entra uma vez dentro do Pingo, num login só dele, pra não mexer no seu `~/.cline`; cada resposta roda com uma pasta pessoal própria, pra não carregar suas rules, skills, workflows, hooks, plugins e servidores MCP; as ferramentas de arquivo, shell, editor, subagentes e times do próprio Cline ficam desligadas; só o gateway do Pingo; a telemetria do Cline fica desligada. O modelo vai como `<provedor>/<modelo>` (por exemplo `cline/anthropic/claude-sonnet-4.5`); imagens não vão. Instala com `npm install -g cline` (macOS, Linux e Windows) |
| [Hermes](https://hermes-agent.nousresearch.com) | Os provedores do seu `~/.hermes/config.yaml` | Roda com uma pasta do Hermes só dela, pra suas skills, servidores MCP e memórias não entrarem; usa os seus logins de provedor; precisa da 0.22 ou mais nova |

Cada agente escolhe o harness e o modelo, então um time pode misturar: Opus pra corrigir, GPT pra revisar, Haiku pra rotear.

**Atrás do gateway da empresa?** Se o seu Claude Code ou Codex já manda os pedidos pro proxy de IA da empresa, os agentes do Pingo vão pelo mesmo caminho, sem configuração extra. A telemetria e os relatórios de erro de um harness no gateway ficam desligados, e a lista de modelos vem do próprio gateway. Pra usar só o gateway, desmarque os outros harnesses em **Configurações → Modelos**.

## Instalar

Requer Node.js 24 ou superior. No terminal, execute:

```sh
git clone https://github.com/jussiesouto/pingo-open-source.git
cd pingo-open-source
npm ci
npm run build
npm run server
```

Em outro terminal, na mesma pasta, execute `npm run server -- link` e abra o endereço no navegador. Para desenvolvimento local da interface desktop, use `npm run dev`. [Guia do servidor](docs/server.md).

## No dia a dia

| | |
|---|---|
| **⌘K** | Ir pra qualquer canal, conversa, agente ou página digitando o nome |
| **⌘N** | Novo canal |
| **⌘1 … ⌘9** | Os canais, na ordem da barra lateral |
| **⌘,** | Configurações |
| **Botão direito** | Num canal: agentes, renomear, excluir. Num agente: mensagem, editar, arquivar |

No Linux e no Windows, use **Ctrl** no lugar do **⌘**. Fechar a janela deixa o Pingo rodando na bandeja do sistema, perto do relógio (rotinas e gatilhos continuam); pra encerrar, use o ícone da bandeja.

- **Conectar uma ferramenta:** **Conectores → Adicionar**, cole o endereço do servidor MCP. Os com OAuth abrem o navegador; os outros pedem um token. Depois, na página de cada agente, escolha o acesso dele a cada conector.
- **Agentes arquivados** saem da barra lateral e param de responder, mas o histórico e os recibos ficam. Eles aparecem em **Arquivados**, pra reativar.
- **Aprovar pelo celular:** conecte o bot do Telegram em **Configurações → Celular**; aprovações e perguntas chegam com os botões.
- **Missões**, na barra lateral, levam você pelo resto fazendo: falar com o seu agente, aprovar algo, conectar uma conta, montar um segundo agente, deixar algo no automático, guardar algo que importa.

## Como funciona

```mermaid
flowchart LR
  subgraph Mac["Seu computador"]
    UI["Janela<br/>(React)"] <-->|MessagePort| Core["Núcleo<br/>SQLite · respostas · memória · rotinas"]
    Core -->|"um turno, isolado"| CLI["CLI do harness<br/>claude · codex · cursor · grok · cline · opencode · pi"]
    CLI -->|"URL secreta por turno<br/>só as ferramentas do agente"| GW["Gateway MCP do Pingo"]
    GW --> Tools["Conectores (MCP)<br/>computador · navegador · memória"]
    GW -.->|"ação de escrita"| OK{{"Sua aprovação"}}
  end
  CLI --> Model["Sua assinatura<br/>ou gateway da empresa"]
```

- **Processo principal** (Electron): a janela, as notificações, os navegadores dos agentes, o cofre do sistema (as Chaves do macOS, o chaveiro do Linux, a proteção de dados do Windows).
- **Núcleo** (um utility process): SQLite, harnesses, respostas, conectores, memória e rotinas. Nenhum trabalho de agente roda na janela.
- **Cada resposta** abre a CLI do harness isolada da sua configuração pessoal, sem ferramentas embutidas e sem sessão salva. O Pingo monta o contexto a cada turno: o workspace, as instruções do agente, as memórias e skills dele e a conversa recente.
- **O gateway** é um servidor MCP local e a única fonte de ferramentas da CLI. Cada turno recebe uma URL secreta com só as ferramentas daquele agente; qualquer outra chamada é recusada. As chamadas sensíveis param ali e viram uma aprovação, que roda exatamente a chamada que você viu.

Mais sobre o modelo de permissões em [SECURITY.md](SECURITY.md).

## Seus dados

Tudo fica em `~/Library/Application Support/Pingo/` (no Linux, `~/.config/Pingo/`; no Windows, `%APPDATA%\Pingo`): o banco (`pingo.db`), um backup por dia em `backups/`, a pasta do computador de cada agente e os arquivos que eles mostram. Senhas e tokens dos conectores são criptografados com uma chave das Chaves do macOS (no Linux, do chaveiro do sistema; no Windows, protegida pelo login do seu usuário) antes de chegar ao banco.

<details>
<summary>Desinstalar</summary>

1. Feche o Pingo (⌘Q) e apague `/Applications/Pingo.app`.
2. Pra apagar também os dados: `rm -rf ~/Library/Application\ Support/Pingo`.
3. Se usou o computador Linux, apague os containers `pingo-*` no Docker Desktop.
4. Se quiser, apague o item **Pingo Safe Storage** no app Acesso às Chaves.

No Linux: encerre o Pingo pelo ícone da bandeja e rode `sudo apt remove pingo` (ou apague `~/.local/bin/Pingo.AppImage` e `~/.local/share/applications/pingo.desktop`). Os seus dados ficam em `~/.config/Pingo`.

No Windows: encerre o Pingo pelo ícone perto do relógio e desinstale em **Configurações › Aplicativos › Aplicativos instalados**. Os seus dados ficam em `%APPDATA%\Pingo`; apague essa pasta pra removê-los também.
</details>

<details>
<summary>Problemas comuns</summary>

**O Claude Code aparece como "não instalado".**
O Pingo procura o `claude` no mesmo `PATH` do seu Terminal. Rode `which claude`: se não aparecer nada, a instalação não terminou. Se aparecer, feche o Pingo (⌘Q) e abra de novo.

**O Claude Code aparece como "não logado".**
Rode `claude auth login` no Terminal e clique em **Verificar de novo** em Configurações.

**Um agente parou no limite.**
Cada agente tem um limite mensal de tokens. Aumente na página dele, ou veja o uso em **Uso e limites**.

**"O Docker não está rodando" ao ligar o computador Linux.**
No Mac, instale e abra o [Docker Desktop](https://www.docker.com/products/docker-desktop/). No Linux, instale o Docker Engine (`sudo apt install docker.io`) e inicie (`sudo systemctl start docker`), ou use o Docker Desktop. Sem Docker, escolha **Nenhum** ou **Este computador** como computador do agente.

**"Seu usuário não tem acesso ao Docker" (Linux).**
Entre no grupo `docker` com `sudo usermod -aG docker $USER`, saia e entre de novo na sessão.

**Um conector precisa de autorização.**
Clique em **Autorizar no navegador**, na página do agente ou em Conectores, e entre na ferramenta.

**"Este Linux não tem um chaveiro aberto" ao salvar uma senha.**
O Pingo guarda senhas só no chaveiro do sistema. Instale o `gnome-keyring` ou outro Secret Service (ou ative o KWallet, no KDE), saia e entre de novo na sessão e tente outra vez. Funciona em qualquer desktop ou compositor, desde que o chaveiro esteja destravado.

**O AppImage não abre no Ubuntu 24.04 em diante.**
O Ubuntu restringe o isolamento que apps Electron usam. Instale o .deb: ele traz o perfil do AppArmor que libera isso.

**"O Windows protegeu o computador" ao abrir o instalador.**
O instalador não tem assinatura de código, então o SmartScreen ainda não o conhece. Clique em **Mais informações** e depois em **Executar assim mesmo**, ou instale pelo comando do PowerShell, que não recebe o aviso. Num PC da empresa, a TI pode bloquear apps sem assinatura.

**O macOS pede as Chaves depois de atualizar da 0.1.0.**
A 0.1.0 não era assinada com o certificado da Apple do Pingo; as versões seguintes são, então ele pede só essa vez. Clique em **Sempre Permitir**.
</details>

## Desenvolvimento

```bash
git clone https://github.com/jussiesouto/pingo-open-source.git
cd pingo-open-source
npm install
npm run dev
```

Precisa do Node 24+ e de um harness logado. O `npm run dev` guarda os dados em `~/Library/Application Support/Pingo Open Source Dev` (no Linux, `~/.config/Pingo Open Source Dev`), separado do Pingo instalado. Com `PINGO_FAKE_ENGINES=1`, os agentes respondem com um motor de teste e um time de exemplo, sem assinatura nenhuma.

| Comando | O que faz |
|---|---|
| `npm run dev` | O app com hot reload |
| `npm run typecheck` | Checa os tipos |
| `npm test` | Os testes do núcleo: parsers das CLIs com saídas gravadas, contexto, respostas, limites, governança, rotinas, memória |
| `npm run build` | Gera o build em `out/` |
| `node scripts/screens.mjs <pasta>` | Abre o build com Playwright num banco temporário e salva screenshots |


Leia o [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir um pull request (o código, os comentários e os commits são em inglês). O documento de design original está em [docs/spec-mvp.md](docs/spec-mvp.md).

## Comunidade

Dúvidas, bugs e pedidos de funcionalidade vão para as [Issues do GitHub](https://github.com/jussiesouto/pingo-open-source/issues).

## Licença

[Apache-2.0](LICENSE). O Pingo não é afiliado à Anthropic, à OpenAI nem a nenhuma das ferramentas a que ele se conecta.

Os apps do computador rodam sobre o [agent-desktop](https://github.com/vercel-labs/agent-desktop), da Vercel Labs (Apache-2.0), instalado à parte. Obrigado!

Os avatares desenhados dos agentes vêm do [Open Bot Avatar](https://github.com/DominikScholz/open-bot-avatar), de Dominik Scholz (MIT), com a galeria dele. Obrigado!
