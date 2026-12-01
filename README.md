ï»¿<p align="right"><b>ê°Å¸â¡Â§ê°Å¸â¡Â· PortuguêÂªs</b> êÂ· <a href="README.en.md">ê°Å¸â¡Âºê°Å¸â¡Â¸ English</a></p>

<p align="center">
  <img src="assets/os-coach-banner.png" alt="OS Coach, o Arquiteto de Sistemas de IA: vocêÂª constrêÂ³i a base. As seis camadas Identidade, Contexto, Regras, Skills, Tools e Agentes formando o Agentic OS, sob o lema arquitetura, lêÂ³gica e estrutura. NêÂ£o êÂ© sobre executar, êÂ© sobre estruturar a fundaêÂ§êÂ£o." width="100%">
</p>

# /os-coach

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


ê°Å¸âË **Guia visual (landing + passo a passo):** [https://linnoff88-dev.github.io/arckhe-os-coach](https://linnoff88-dev.github.io/arckhe-/)

> **O que êÂ© isto, em uma frase:** uma skill do Claude Code que pega na sua mêÂ£o e te guia, passo a passo, na construêÂ§êÂ£o do seu prêÂ³prio **OS agêÂªntico** (um sistema operacional feito de arquivos, que entende o seu objetivo e trabalha por vocêÂª), uma camada de cada vez, dentro de qualquer pasta. VocêÂª nêÂ£o precisa saber programar. A skill faz o trabalho têÂ©cnico. VocêÂª sêÂ³ toma as decisêÂµes.

Pense nela como um treinador particular. VocêÂª diz aonde quer chegar, ela faz duas ou trêÂªs perguntas em portuguêÂªs claro, e entêÂ£o **constrêÂ³i os arquivos e pastas de verdade** para vocêÂª, explicando o que fez e por quêÂª. SessêÂ£o apêÂ³s sessêÂ£o, ela lembra exatamente onde vocêÂª parou.

Tudo se apoia numa êÂºnica ideia: **um OS agêÂªntico êÂ©, na maior parte, encanamento. O modelo de IA êÂ© os 20% baratos.** VocêÂª nêÂ£o consegue conversar com os seus dados se os bastidores estêÂ£o uma bagunêÂ§a. Por isso a skill arruma os bastidores primeiro, e sêÂ³ depois empilha capacidade em cima.

<p align="center">
  <img src="assets/os-layers.png" alt="O OS AgêÂªntico: seis camadas construêÂ­das de baixo para cima, Identidade, depois Substrato, depois Regras, depois Skills, depois Ferramentas, depois Agentes" width="100%">
</p>

> Seis camadas, construêÂ­das de baixo para cima. A Identidade êÂ© a fundaêÂ§êÂ£o, o Substrato (os bastidores) êÂ© a maior camada, e os Agentes ficam no topo, sêÂ³ depois que tudo abaixo deles estêÂ¡ firme.

---

## O que ela faz

VocêÂª roda `/os-coach` dentro de qualquer pasta e diz qual êÂ© o seu objetivo. A skill:

1. **Inicia um OS de verdade** naquela pasta, registra o seu objetivo com as suas prêÂ³prias palavras, e lembra exatamente onde vocêÂª estêÂ¡ entre as sessêÂµes, num arquivo `memory.md`.
2. **Treina uma camada de cada vez.** Faz 2 ou 3 perguntas em portuguêÂªs simples, espera a sua resposta, entêÂ£o constrêÂ³i os arquivos e pastas de verdade para vocêÂª e explica o que criou e por quêÂª.
3. **Nunca fala como um manual.** Sem jargêÂ£o. Quando uma palavra têÂ©cnica êÂ© inevitêÂ¡vel, ela ganha uma frase curta e uma analogia do dia a dia. Ela assume que vocêÂª nunca abriu um terminal na vida.
4. **Se recusa a ser genêÂ©rica.** Toda sugestêÂ£o êÂ© ancorada no seu objetivo real e no que de fato estêÂ¡ na sua pasta agora, nêÂ£o em conselho de manual.
5. **Audita quando vocêÂª pedir.** PeêÂ§a uma avaliaêÂ§êÂ£o e ela pontua todas as seis camadas em relaêÂ§êÂ£o ao seu objetivo, te dêÂ¡ os trêÂªs prêÂ³ximos movimentos de maior alavancagem em ordem de prioridade, e escreve o relatêÂ³rio em `OS-AUDIT.md`.
6. **Protege o que vocêÂª marca como sensêÂ­vel.** Se vocêÂª marca um campo como privado, ela nunca escreve aquele valor na pasta; guarda no lugar uma referêÂªncia que nêÂ£o te identifica.

---

## As seis camadas

Ela constrêÂ³i e audita as camadas na ordem que realmente funciona.

| # | Camada | O que êÂ© | Mora em |
|---|---|---|---|
| 1 | **Identidade** | A alma. Quem êÂ© este OS, quem ele serve, do que ele se recusa a fazer. | `CLAUDE.md` |
| 2 | **Substrato / Contexto** | Os bastidores. O conhecimento destilado em que o OS roda. A maior camada. | `substrate/` |
| 3 | **Regras & Hooks** | As cercas. RestriêÂ§êÂµes preto-no-branco e reflexos automêÂ¡ticos. | `rules/` |
| 4 | **Skills** | Os verbos conquistados. Tarefas repetêÂ­veis empacotadas para rodar igual toda vez. | `skills/` |
| 5 | **Ferramentas / ConexêÂµes** | Os fios para fora. ConexêÂµes somente-leitura e bem delimitadas a fontes de dados reais. | `tools.md` |
| 6 | **Agentes** | PapêÂ©is com julgamento que orquestram as skills. | `agents/` |

---

## Como uma sessêÂ£o flui

VocêÂª dêÂ¡ sempre sêÂ³ um pequeno passo por vez. O treinador faz 2 ou 3 perguntas em portuguêÂªs claro, constrêÂ³i os arquivos de verdade quando vocêÂª responde, anota onde vocêÂª estêÂ¡, e te aponta a prêÂ³xima camada. Tudo lêÂª e escreve num mesmo `memory.md`, entêÂ£o ele sempre sabe de onde vocêÂª parou, mesmo sessêÂµes depois. PeêÂ§a uma auditoria a qualquer momento e ele pontua o OS inteiro em relaêÂ§êÂ£o ao seu objetivo e devolve o resultado para dentro do ciclo.

<p align="center">
  <img src="assets/coach-loop.png" alt="O loop de treino: perguntar, construir, persistir, prêÂ³ximo, todos lendo e escrevendo no memory.md, com a auditoria realimentando o ciclo" width="100%">
</p>

1. **Pergunta** algumas perguntas simples sobre a camada atual, entêÂ£o para e espera.
2. **ConstrêÂ³i** o arquivo ou pasta de verdade daquela camada quando vocêÂª responde, sob medida para o seu objetivo.
3. **Persiste** a decisêÂ£o e o seu lugar em `memory.md`, para que nada se perca entre os turnos.
4. **PrêÂ³ximo**, segue para a camada de baixo ou de cima conforme a ordem de construêÂ§êÂ£o mandar.
5. **Audita** quando vocêÂª pede, pontuando cada camada em relaêÂ§êÂ£o ao seu objetivo e escrevendo `OS-AUDIT.md`, que realimenta os prêÂ³ximos movimentos.

---

## Novidades de outubro de 2026

As seis camadas sêÂ£o as mesmas. O treino e a auditoria passaram a cobrar o que o ecossistema ARCKHÉ aprendeu desde junho:

- **Identidade portêÂ¡til e que aprende:** `AGENTS.md` para o Codex e outros agentes lerem o mesmo OS, e as seêÂ§êÂµes `## Self-learning` + `## Lessons` no `CLAUDE.md` (cada correêÂ§êÂ£o vira regra de uma linha).
- **Substrato que atravessa sessêÂµes:** `context/current-state.md`, `tasks/current.md` e `handoffs/latest.md` (com cêÂ³pia datada em `handoffs/history/`).
- **Regras com nêÂ­vel de permissêÂ£o e registro de falhas:** N0 (sêÂ³ conversa) atêÂ© N4 (age sozinho, sem aviso), e um `FALHAS.md` com uma linha por erro; o erro que repete vira regra fixa ou gancho.
- **Skills, Tools e Agentes:** gatilho claro em cada skill, nêÂ­vel de permissêÂ£o em cada conexêÂ£o, modelo escolhido num arquivo sêÂ³, e um segundo revisor antes do que êÂ© importante sair.
- **Opcional, depois dos Agentes:** uma pasta `longrun/` com objetivo e prova de pronto para o OS trabalhar horas sozinho ([kit ExecuêÂ§êÂ£o Longa](https://linnoff88-dev.github.io/arckhe-/guia/)).

Curso completo com todos esses pontos: [Engenharia de Sistemas Operacionais de IA (AIOS)](https://linnoff88-dev.github.io/arckhe-/).

---

## Comandos

```
/os-coach start <seu objetivo>   ComeêÂ§a um OS novinho em folha
/os-coach next                   Vai para a prêÂ³xima camada nêÂ£o terminada e treina ela
/os-coach layer <nome>           Pula para uma camada especêÂ­fica (identity, substrate, rules, skills, tools, agents)
/os-coach status                 Mostra o mapa de progresso a partir da memêÂ³ria
/os-coach audit                  Pontua o OS inteiro em relaêÂ§êÂ£o ao seu objetivo e te dêÂ¡ os prêÂ³ximos passos
/os-coach help                   Explica o que ela faz e mostra os comandos
```

---

## InstalaêÂ§êÂ£o

```bash
cp -r os-coach ~/.claude/skills/
```

Depois, dentro de qualquer pasta que vocêÂª queira transformar num OS:

```
/os-coach start Quero nunca mais perder o prazo de um cliente
```

### PrêÂ©-requisitos

- [Claude Code](https://claude.com/claude-code) instalado
- êâ° sêÂ³ isso. Sem dependêÂªncias, sem chaves de API, sem etapa de build.

---

## O que ela cria

Tudo aparece na pasta em que vocêÂª a roda, entêÂ£o a pasta *êÂ©* o OS:

- `memory.md`, o estado corrente, para o treinador sempre saber de onde vocêÂª parou.
- `CLAUDE.md`, a sua camada de Identidade, o arquivo-alma enxuto que o OS inteiro lêÂª primeiro.
- `substrate/sources.md` e `substrate/compendium.md`, os bastidores.
- `rules/always.md` e `rules/never.md`, as suas cercas.
- `skills/<nome>/SKILL.md`, a sua primeira tarefa repetêÂ­vel.
- `tools.md`, as conexêÂµes somente-leitura de que o seu objetivo precisa.
- `agents/<nome>/AGENT.md`, o primeiro papel que vale promover, uma vez que as skills existam.
- `OS-AUDIT.md`, um boletim guardêÂ¡vel sempre que vocêÂª roda uma auditoria.

---

## Um exemplo de verdade

Aqui estêÂ¡ uma execuêÂ§êÂ£o real, condensada. Uma fotêÂ³grafa de casamento autêÂ´noma quer parar de perder prazos. Os clientes aparecem como `Casal A`, `Casal B` porque a fotêÂ³grafa marcou os nomes dos clientes como sensêÂ­veis, entêÂ£o o treinador guarda referêÂªncias que nêÂ£o identificam em vez dos nomes reais.

**VocêÂª:**

```
/os-coach start Eu vivo perdendo prazos de cliente e quero nunca mais atrasar uma entrega
```

O OS Coach confirma o objetivo, prepara a pasta, e faz trêÂªs perguntas curtas: para quem isto êÂ©, a êÂºnica pergunta que vocêÂª gostaria de poder simplesmente fazer a ele, e uma coisa que ele deve sempre fazer mais uma que ele nunca deve fazer. VocêÂª responde: sêÂ³ eu; "o que vence nos prêÂ³ximos 10 dias e do que eu jêÂ¡ estou atrasada"; sempre me avise dentro de 3 dias de uma data contratada; nunca mande mensagem para um cliente sem a minha aprovaêÂ§êÂ£o. Ele entêÂ£o escreve o seu arquivo de Identidade:

```markdown
# Quem eu sou
Eu sou o sistema operacional de uma fotêÂ³grafa de casamento autêÂ´noma. Eu existo para que nenhuma entrega de cliente atrase nunca.
...
## Recusas inegociêÂ¡veis (nunca)
- Eu nunca mando mensagem para um cliente sem vocêÂª ler e aprovar antes.
- Eu nunca deixo um prazo passar em silêÂªncio. Se algo estêÂ¡ em risco, eu levanto a bandeira alto.
```

**VocêÂª:** `/os-coach next`

Ele abre o Substrato, pergunta onde moram os seus agendamentos e o que êÂ© sensêÂ­vel, entêÂ£o constrêÂ³i um rastreador que calcula os dois prazos a partir da data de cada casamento (a prêÂ©via êÂ© casamento mais 1 semana, a galeria completa êÂ© casamento mais 6 semanas) e responde a sua pergunta na hora:

```
Dentro de 3 dias, a sua linha de sempre-avisar acabou de disparar:
- Casal B, galeria completa vence em 2026-07-01 (faltam 3 dias)

Vencendo dentro de 10 dias:
- Casal C, prêÂ©via vence em 2026-07-02 (faltam 4 dias)
```

**VocêÂª:** `/os-coach audit`

```
## Boletim
| Camada     | Nota        | Por quêÂª |
|------------|-------------|---------|
| Identidade | SêÂ³lida      | O CLAUDE.md declara a missêÂ£o e duas recusas. |
| Substrato  | Iniciada    | O rastreador responde "vence em breve" mas ainda nêÂ£o "jêÂ¡ estêÂ¡ atrasado" atêÂ© vocêÂª marcar o que foi entregue. |
| Regras     | Faltando    | As referêÂªncias dos clientes agora moram na pasta sem nada impedir um backup pêÂºblico. |

## Os trêÂªs movimentos que mais importam
1. Regras: escreva rules/never.md (nunca faêÂ§a backup pêÂºblico desta pasta). Um vazamento nêÂ£o tem como desfazer, e uma galeria vence em 3 dias.
2. Substrato: marque quais galerias foram entregues para que "vence em breve" tambêÂ©m consiga responder "jêÂ¡ estêÂ¡ atrasado".
3. Skills: transforme a checagem de prazo em um comando repetêÂ­vel.
```

Sua pasta agora se parece com isto:

```
photo-os/
  CLAUDE.md          # Identidade, a alma
  memory.md          # de onde vocêÂª parou
  substrate/
    sources.md       # onde os dados reais moram
    compendium.md    # o rastreador de prazos
  OS-AUDIT.md        # o boletim mais recente
```

Cada arquivo êÂ© real, ancorado no seu objetivo, e seu para guardar.

---

## Como ela êÂ© construêÂ­da

- `SKILL.md`, o controlador. êâ° invocada sêÂ³ pelo usuêÂ¡rio, guarda as regras de ouro (fale como gente, um pequeno passo por vez, quem constrêÂ³i êÂ© vocêÂª, nunca seja genêÂ©rica, sempre persista, proteja dados sensêÂ­veis, sem travessêÂµes), as guardas, e a lêÂ³gica de cada fluxo.
- `references/layer-playbook.md`, o detalhe de treino de cada camada: uma explicaêÂ§êÂ£o em portuguêÂªs claro, uma analogia, as 2 ou 3 perguntas a fazer, o artefato a construir, e a checagem de pronto.
- `references/audit-rubric.md`, como pontuar cada camada (Faltando, Iniciada, SêÂ³lida, Compondo), o teste de nêÂ£o-genêÂ©rico, a precedêÂªncia de priorizaêÂ§êÂ£o, e as checagens de campo sensêÂ­vel e de escrita de volta.

As referêÂªncias sêÂ£o carregadas sêÂ³ quando necessêÂ¡rio, entêÂ£o o controlador fica enxuto.

---

## OS Coach êâ OpenClaw: vocêÂª constrêÂ³i a base, ele roda o agente

O OS Coach **nêÂ£o executa** tarefas por vocêÂª no dia a dia. Ele **estrutura a fundaêÂ§êÂ£o**: Identidade, Substrato, Regras, Skills, Ferramentas e Agentes, a arquitetura sobre a qual um agente confiêÂ¡vel consegue rodar. **Primeiro vocêÂª constrêÂ³i a base; sêÂ³ depois um agente entra em execuêÂ§êÂ£o em cima dela.**

êâ° aêÂ­ que entra uma plataforma de execuêÂ§êÂ£o como o **OpenClaw** (o "Jarvis" que roda os agentes): ela pega a base que vocêÂª preparou aqui e a coloca para trabalhar, mensagens (WhatsApp, Telegram, e-mail), automaêÂ§êÂµes, ferramentas e dashboards. **O OS Coach prepara a base; o OpenClaw roda o agente.**

<p align="center">
  <img src="assets/os-coach-vs-openclaw.png" alt="OS Coach versus OpenClaw: êÂ  esquerda o OS Coach constrêÂ³i a base (arquitetura, lêÂ³gica e estrutura: Identidade, Contexto, Regras, Skills, Tools, Agentes, formando o Agentic OS); êÂ  direita o OpenClaw roda o agente em execuêÂ§êÂ£o (mensagens, automaêÂ§êÂµes, ferramentas e dashboards, monitorando, tomando aêÂ§êÂµes, aprendendo e entregando resultados)" width="100%">
</p>

> **VocêÂª constrêÂ³i a base. Ele roda o agente.** O erro nêÂº 1 êÂ© pular direto para a execuêÂ§êÂ£o sem fundaêÂ§êÂ£o, e êÂ© por isso que o OS Coach vem primeiro.

---

## Perguntas frequentes

**Eu preciso saber programar?**
NêÂ£o. O treinador faz todo o trabalho têÂ©cnico, ele cria os arquivos e pastas para vocêÂª. VocêÂª sêÂ³ responde perguntas em portuguêÂªs claro e toma as decisêÂµes. Ele assume que vocêÂª nunca abriu um terminal.

**Meus dados saem da minha mêÂ¡quina?**
NêÂ£o. Tudo o que ele constrêÂ³i sêÂ£o arquivos comuns na pasta em que vocêÂª o rodou. A camada de Ferramentas conecta êÂ s suas fontes em modo somente-leitura e mantêÂ©m segredos (senhas, chaves) fora da pasta. Se vocêÂª marca um campo como sensêÂ­vel, o treinador guarda uma referêÂªncia que nêÂ£o te identifica em vez do valor real, e nunca escreve um arquivo que diz excluir um campo e entêÂ£o o inclui.

**Quanto custa ou o que exige?**
SêÂ³ o Claude Code. Sem chaves de API, sem dependêÂªncias, sem etapa de build. VocêÂª roda `/os-coach` e vai.

**E se uma camada ainda nêÂ£o se aplica a mim?**
O treinador a marca como `nêÂ£o iniciada` com um motivo de uma linha, em vez de inventar trabalho para inglêÂªs ver, e segue em frente. VocêÂª nunca êÂ© empurrado a construir um agente antes de existirem as skills que ele orquestraria.

**Em que isso difere de sêÂ³ escrever um `CLAUDE.md`?**
Um `CLAUDE.md` êÂ© apenas a camada de Identidade. O OS Coach constrêÂ³i todas as seis camadas, mantêÂ©m elas coerentes, e as audita em relaêÂ§êÂ£o ao seu objetivo ao longo do tempo. A Identidade êÂ© a alma, mas o substrato, as regras, as skills, as ferramentas e os agentes sêÂ£o o que fazem o OS de fato trabalhar.

**Isso êÂ© sêÂ³ para empresas?**
NêÂ£o. Qualquer objetivo com bastidores funciona: uma prêÂ¡tica de pesquisa, uma busca por emprego, uma casa, um pipeline criativo. Se vocêÂª tem conhecimento espalhado e uma coisa que gostaria de poder simplesmente perguntar, serve.

**Onde ele guarda de onde eu parei?**
No `memory.md` da sua pasta. Toda execuêÂ§êÂ£o o lêÂª primeiro e o atualiza por êÂºltimo, entêÂ£o vocêÂª pode parar no meio de uma construêÂ§êÂ£o e retomar depois, mesmo numa sessêÂ£o nova, sem perder o seu lugar.

**Posso editar o que ele constrêÂ³i?**
Pode, e deve. Os arquivos sêÂ£o seus. Edite-os direto, entêÂ£o rode `/os-coach audit` para ver como as suas mudanêÂ§as pontuam em relaêÂ§êÂ£o ao seu objetivo.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>