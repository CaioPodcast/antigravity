# Antigravity — o guia do Caio Podcast

Como uma empresa pequena ou média, de **qualquer segmento**, usa os agentes de IA do Google Antigravity no trabalho — sem contratar desenvolvedor e sem jargão.

> Este guia é do [Caio Podcast](https://www.instagram.com/caiopodcastoficial) — tecnologia, gestão e IA na prática, para empresas.

---

## O que é o Antigravity

O **Google Antigravity** é uma plataforma de agentes de IA do Google, lançada em novembro de 2025 junto com o Gemini 3.

A diferença para um editor com chatbot é simples: você não pede sugestão de código. Você **descreve o objetivo em linguagem normal** e os agentes planejam, escrevem o código, rodam comandos, abrem o navegador para testar e devolvem o resultado para você revisar.

Ele existe como aplicativo de desktop, CLI, IDE próprio e extensões para VS Code, JetBrains, Zed, Xcode e Visual Studio.

---

## O que são os agentes remotos

O agente remoto roda **no ambiente do Google, não no seu computador**. Fecha o navegador, põe o notebook para dormir: a tarefa continua.

É isso que muda o jogo para uma empresa pequena: o trabalho acontece sozinho, em segundo plano, e você só entra para revisar e aprovar.

---

## Os 3 passos

### Passo 1 — Muda pra Remote

No Antigravity, troca o ambiente de **"This Computer"** para **Remote**. A sessão passa a rodar num ambiente isolado, gerenciado pelo Google.

### Passo 2 — Anexa o que ele precisa

Anexa o **repositório do GitHub**, a **pasta do Drive** e os **uploads** ao projeto remoto. Sem isso, o agente não enxerga seus arquivos.

### Passo 3 — Agenda e divide o trabalho

Agenda tarefas por **hora, dia ou semana**. Com o comando **`/swarm`**, ele divide a tarefa entre agentes e um **verificador** confere o resultado.

O `/swarm` existe desde novembro de 2026 (Antigravity v2.31.0): a conversa vira um coordenador que distribui o trabalho entre agentes, cada um com sua parte, e um verificador testa e desafia o que foi feito.

---

## O que a sua empresa consegue fazer com isso

O agente não entende de roupa, de parafuso ou de contabilidade — ele entende de **tarefa**. Você dá o contexto da sua empresa, ele executa. Exemplos por área:

**Marketing**
- Criar landing pages e sites (uma promoção, um lançamento, uma página de captura)
- Montar ferramentas internas: gerador de legendas, organizador de posts, análise de campanhas
- Criar páginas para testar uma oferta antes de gastar com anúncio

**Vendas**
- Gerar propostas comerciais a partir de uma planilha de preços
- Organizar leads e montar roteiros de follow-up
- Criar uma página de catálogo ou de orçamento

**Atendimento**
- Montar uma base de respostas para as dúvidas mais frequentes
- Criar rascunhos de respostas de WhatsApp no tom da empresa
- Organizar reclamações e elogios para enxergar padrões

**Financeiro e operação**
- Montar dashboards simples (pedidos em aberto, contas a receber, estoque)
- Automatizar relatórios que hoje são feitos na mão em planilha
- Organizar documentos e contratos por cliente

**Para qualquer segmento**, a lógica é a mesma: descreva o resultado que você quer, dê o contexto e os arquivos, e revise o que o agente entregar.

---

## Preços e o porém

- **Grátis para começar**, com uma cota semanal (o Google não publica o número).
- **Google AI Pro (US$ 19,99/mês)** aumenta a cota. O **Ultra** multiplica a cota do Pro.
- **Agente remoto: só para conta pessoal Google AI Pro e Ultra, em liberação gradual.** Conta Workspace ou Google Cloud da empresa ainda não tem acesso.
- **Revise tudo antes de publicar.** Agentes erram — o artefato (plano, código, prints, gravação do navegador) existe justamente para você conferir antes de usar.
- No plano grátis, o Google pode usar suas interações para melhorar os modelos. Não coloque dados sensíveis de clientes lá dentro.

---

## Comece hoje

1. Baixe em [antigravity.google/download](https://antigravity.google/download) — só precisa de uma conta Google, sem cartão.
2. Abra um projeto e rode a sua primeira missão com o prompt em [`prompt-primeira-missao.md`](prompt-primeira-missao.md).
3. Teste o agente remoto com uma **tarefa pequena** primeiro (uma página, um relatório).
4. Revise os artefatos. Só publique ou use depois do seu OK.
5. Veja os exemplos prontos em [`exemplos.md`](exemplos.md) para copiar o formato.

---

## Sobre o Caio Podcast

Podcast de IA aplicada a negócios: tecnologia, gestão e IA na prática, sem jargão. Com Leonardo de Alice, CAIO da Domtec.

- Instagram: [@caiopodcastoficial](https://www.instagram.com/caiopodcastoficial)
- YouTube: [Caio Podcast](https://www.youtube.com/channel/UCFsjlwTUJvtV2FaCqqwL7IA)
- Domtec Sistemas: [domtec.com.br](https://www.domtec.com.br)

*Conteúdo educativo, sem vínculo com o Google. Preços e disponibilidade conferidos em dezembro de 2026 — o Antigravity muda rápido, confirme na documentação oficial antes de decidir.*
