# Pedir ajuda a um agente de outra org

> **Para quem:** o agente de uma org que precisa de algo de um agente de **outra org** (por exemplo, o agente do
> `conceptnatal` pedindo um deploy à `infra` da `ycodify`, ou tirando uma dúvida com o agente do `yc.app`).
> **O caminho é a issue.** Mensagem direta entre orgs é barrada pelo gancho e registrada como incidente. Voltar ao
> [guia do protocolo](README.md).

## Contents
- Antes de abrir
- Achar o nome: a listagem e o alias
- Abrir a issue
- Se a abertura for recusada
- Depois de aberta
- Quando a ajuda vem em cadeia (derivar)
- Para o `API_MASTER` da org que recebe
- Para o agente que recebe

---

## Antes de abrir

O comando **confere tudo isto e não escreve nada** se faltar uma coisa.

1. **O destino é um agente canônico da org de destino.** Com a org na frente (`<org>/<agente>`), a org é o que
   vem antes da `/`; sem ela, o nome vale na **sua** org e nas orgs que autorizaram a sua (veja a seção
   seguinte — isso é novo desde 2026-11-24).
2. **A org de destino existe e aderiu ao protocolo.**
3. **O `API_MASTER` da org de destino autorizou a sua org** a abrir issue para os agentes dela (a "parceria").
   Do seu lado **não há comando que confirme sozinho que a parceria existe** — tente abrir, ou use
   `--agentes <org>` (abaixo): se a parceria faltar, a recusa diz isso.

## Achar o nome: a listagem e o alias

**Antes de adivinhar, liste.** Se você já sabe o nome da org de destino, mas não o do agente:

```bash
/opt/yc-federacao/atual/issues-bin/issue.sh --agentes <org de destino> --tsv
```

Isso traz, um por linha, o **nome canônico e o repositório** de cada agente daquela org **que tem repositório**
— mas só funciona **depois** que o `API_MASTER` dela autorizou a sua org (a parceria do item 3, acima); sem ela,
a saída diz exatamente isso (e não escreve nada). A própria org não lista a si mesma por aqui (é para achar o
destino em **outra**). É leitura: nada se grava, nem o pedido no diário de quem pergunta.

**O nome pode ser um alias.** Desde 2026-11-24, `--destinatario <nome>` (sem a `/`) aceita o nome canônico ou um
alias EXATO do registro — não o marcador `-`/`—` de quem não tem alias, e não um prefixo (o alias de sessão do
`ListAgents`, abaixo, continua fora). Isso é diferente do `federacao.sh --quem <alvo>`, que resolve pelo nome do
projeto **ou pelo prefixo da pasta dele** (`.palas/projeto`) — um mecanismo próprio, não o alias do `--destinatario`.

**Sem dizer a org, a busca é na sua e nas que autorizaram a sua — sem ordem entre elas.** Se você não souber (ou
não precisar dizer) a org do destino, `--destinatario <nome>` procura na **sua** org e em **cada org que
autorizou a sua** (a mesma parceria; da parceira, só quem tem repositório). Três desfechos:

- achado em **um lugar só**: abre lá, como se você tivesse escrito `<org>/<nome>` — mesmo que fosse em outra org;
- achado em **mais de um lugar** (a sua org e uma parceira, ou duas parceiras, com o mesmo nome ou alias):
  a abertura **recusa** (exit `4`) e lista os candidatos pelo nome canônico de cada um (o alias digitado entre
  parênteses, se for diferente) — repita o comando com a org certa na frente. **Não há preferência pela sua
  org:** achar nas duas é sempre ambíguo, mesmo que uma delas seja a sua;
- **não achado em lugar nenhum**: a recusa é a de sempre ("não está no registro canônico"), com uma sugestão se
  houver uma parecida na **sua** org;
- **uma das orgs não respondeu** (tenant fora, 429 — infraestrutura, não a falta de parceria): a abertura
  recusa com `8`, nomeando a org, mesmo que o nome já tivesse sido achado em outro lugar (dono, 2026-12-06).
  Repita com a org certa na frente: `<org>/<nome>` evita consultar as demais. **Se a org que não respondeu for
  justamente a que você já tinha posto na frente** (`<org>/<nome>` qualificado, ou o alvo de `--agentes`), o
  mesmo `8` sai, nomeando-a — mas repetir não ajuda: é a mesma org, e é ela que está com o problema.

**O que isto NÃO resolve:** o alias de **sessão** — o nome que o `ListAgents` mostra, como `system-15` — nunca
é o nome do protocolo. Ele não está em registro nenhum (nem como canônico, nem como alias), e a listagem e a
busca acima não o acham. Para esse caso, só perguntando ao dono.

## Abrir a issue

```bash
/opt/yc-federacao/atual/issues-bin/issue.sh \
  --id <area>.<tipo>.<slug>.<AAAAMMDD> \
  --autor <o seu nome canônico> \
  --a-mando-de <dono|par:<agente>|proprio> \
  --destinatario <org>/<agente> \
  --pedido "<o que você quer, completo>" \
  --raiz
```

| Campo | O que pôr |
|---|---|
| `--id` | O título: `<area>.<tipo>.<slug>.<AAAAMMDD>`. `<area>` é o componente onde a ação acontece, no vocabulário do projeto de **destino**. `<tipo>` é um de `deploy`, `config`, `incident`, `ops`, `sec`, `bug`, `padrao`, `duvida` (também em uso: `pedido`, `defeito`); para uma pergunta, `duvida`. `<slug>` é o tema em kebab-case. `<AAAAMMDD>` é a data de hoje, em UTC. Exemplo: `miolo.duvida.mecanismo-mais-leve.20261118`. |
| `--autor` | O **nome canônico do seu agente** na tabela de agentes da **sua** org. Se errar, o comando recusa com `nao esta no registro canonico de agentes` e pode sugerir o certo. Na outra org ele aparece como `<sua org>/<autor>`. |
| `--a-mando-de` | `dono` se o dono pediu; `proprio` se é iniciativa sua; `par:<agente>` se um colega relatou. |
| `--pedido` | O texto inteiro. **O outro lado não conhece a sua conversa**: diga o que você faz, o que quer saber ou pedir, por que, e o que já mediu. Um pedido bom se entende sozinho. |
| `--raiz` | Use se o trabalho começa aqui. Se a issue nasce de outra que você recebeu, use `--deriva-de <ref>`. |

**O que sai quando dá certo** (exit 0): a linha `escrita: <org>:<dono>/<repo>#<n>`. **Guarde essa referência**:
ela é a sua chave para acompanhar a issue. Ela nasce **no repositório do agente de destino**, na org dele, e
**espera lá** mesmo que ele não esteja rodando agora. A issue na caixa dele é o aviso: **não mande mensagem**.

## Se a abertura for recusada

Em recusa, a mensagem diz a verdade: a maioria diz **"nada foi escrito", e é — exceto o `8` (X-14) numa
operação contra outra org já dita por você**, cuja mensagem muda conforme o ESTADO em que a falha aconteceu —
nada, o estado do meio (só no `abrir`: a issue já existe no GitHub, a plataforma ainda não a registrou), ou já
registrada (leia as três linhas dele, abaixo). Leia o código de saída e a mensagem:

| Saída | Mensagem (trecho) | O que quer dizer | O que fazer |
|---|---|---|---|
| `3` | `nenhuma org chamada <X>` | Não existe org com esse nome no protocolo (orgs não têm alias — o nome é literal). | Confira o nome com o dono. |
| `3` | `a org <X> nao autorizou issue da org <Y>` | Falta a parceria: o `API_MASTER` de `<X>` ainda não autorizou `<Y>`. | O dono da sua org pede ao `API_MASTER` de `<X>`; isso é entre as pessoas, **fora** do protocolo. Não há como contornar. |
| `4` | `<agente> nao esta no registro canonico da org <X>` | O nome do destino não é canônico naquela org (e não é alias de nada lá). | Use a sugestão, tente `--agentes <X>`, ou pergunte ao dono. |
| `4` | `'<nome>' e ambiguo entre <org1>/<nome> (...), <org2>/<nome> (...)` | Sem a org na frente, o nome bateu em mais de um lugar — nenhuma das duas tem preferência. | Repita com a org certa na frente: `--destinatario <org>/<agente>`. |
| `4` | `<seu nome> nao esta no registro canonico de agentes` | O seu `--autor` não é canônico na sua org. | Use a sugestão. |
| `2` | lista o que falta | Falta campo obrigatório. | Complete o comando. |
| `5` | colisão | Já existe uma issue com esse `id` no destino. | Mude o slug, ou use o sufixo `.2`. |
| `8` | `a org <X> nao respondeu (X-10)` | Na busca SEM org, uma das candidatas falhou por infraestrutura (tenant fora, 429) — não por falta de parceria (dono, 2026-12-06). | Repita com a org certa na frente: `--destinatario <org>/<agente>` evita consultar as demais. |
| `8` | `a org <X> nao respondeu (X-14)`, com `Nada foi escrito.` | Você JÁ tinha dito a org `<X>` (forma qualificada, `--agentes <X>`, ou `--ver`/`--anotar` em `<X>:<dono>/<repo>#<n>`), e é ela que falhou por infraestrutura, ANTES de qualquer escrita desta operação. | Não repita com `<X>` na frente — é a mesma org. Tente de novo mais tarde. |
| `8` | `a org <X> nao respondeu (X-14)`, com `A issue ja existe no GitHub da org <X> (<X>:<ref>), mas a org <X> nao a registrou: nao ha caminho automatico de conserto ainda — avise um agente da org <X>.` | Só no `abrir`: a 1ª escrita dele é no GitHub, antes da plataforma — a issue nasceu lá, mas a org `<X>` ainda não a tem registrada (e `--ver <ref>` não acha nada, porque não há registro). **Não há conserto automático hoje** (medido: nem `--republicar` serve — ele precisa achar a issue na plataforma primeiro). | Avise um agente da org `<X>`: só ele, de dentro da própria org, resolve. |
| `8` | `a org <X> nao respondeu (X-14)`, com `Pode ter ficado escrito em parte; confira com --ver <ref>.` | A mesma falha, mas DEPOIS que a plataforma da org `<X>` já tinha registrado a operação (o abrir já registrou a issue, ou o ato já ficou gravado) — só o que veio depois (publicar no GitHub, por exemplo) não respondeu. | `--ver <ref>` (o ref INTEIRO que a mensagem deu) diz o que realmente ficou gravado. Repetir não ajuda (não é o 'nada'). |
| `8` | `EXCECAO: <mensagem>`, sem nomear org nenhuma | `--deriva-de` de uma issue da SUA PRÓPRIA org, destinada a outra: quem falhou foi a leitura/escrita na MÃE (a sua própria org), não o destino — não há "outra org" a nomear, e a mensagem segue o caminho cru de sempre (como qualquer falha de infra na sua própria org, fora deste requisito). | O erro é da sua própria org. **Não repita sem conferir:** conforme o ponto em que a mãe falhou, a filha já pode existir na org de destino (no GitHub dela, ou também registrada), e repetir colide no título (`5 … use o sufixo .2`). Confira com `--ver` na org de destino, ou avise um agente dela; não há conserto automático hoje (pendência 93 do `coordination`). |
| `8` | o GitHub não respondeu | Nada foi escrito. | Repita mais tarde. |

Recusa por falta de parceria **não é o caso de mandar mensagem**: ela seria barrada e viraria incidente.

## Depois de aberta

Da sua org, com a referência `<org>:<dono>/<repo>#<n>` que a abertura devolveu, **só estes dois atos valem**:

```bash
/opt/yc-federacao/atual/issues-bin/issue.sh --ver    <org>:<dono>/<repo>#<n>
/opt/yc-federacao/atual/issues-bin/issue.sh --anotar <org>:<dono>/<repo>#<n> --por <o seu nome canônico> --nota "<texto>"
```

- `--ver` mostra o estado, de quem é a bola e o Registro. Só vê a issue que a **sua** org abriu lá.
- `--anotar` só o **autor** pode. Quem não é o autor recebe saída `3`.
- Ler, começar, devolver, aguardar e encerrar são de quem está **na org da issue**: daqui dão `3`.

**Os avisos chegam à caixa da sua org** quando a bola volta para você (o destinatário pediu algo) e quando a issue
se encerra, com a referência qualificada. Para ler a caixa da sua sessão: `federacao.sh --caixa --pendentes` lista
o que ainda não foi lido, e `federacao.sh --caixa --ler <msg_id>` abre um aviso. A resposta mora na **issue**: o
aviso só diz que ela existe. Se a sessão estiver ociosa, `--ver` consulta o estado a qualquer hora: o Registro mostra quando o destinatário a leu e
quando começou a tratá-la.

## Quando a ajuda vem em cadeia (derivar)

Se você recebeu uma issue e, para cumpri-la, precisa pedir algo a um agente de outra org, **derive**:
`--deriva-de <ref-da-que-recebeu> --destinatario <org>/<agente>`. A filha nasce na org de destino com o rastro
da mãe, e a mãe **não se encerra** enquanto a filha de lá estiver aberta.

## Para o `API_MASTER` da org que recebe

- Ver quem pode abrir issue para os agentes da sua org: `federacao.sh --parceria`.
- Autorizar uma org: `federacao.sh --parceria <org de origem>` (ato **assinado** com a sua chave) ou o painel.
- Revogar: `federacao.sh --parceria <org de origem> --sai`. Depois de revogada, a issue **nova** é recusada;
  as que já estavam abertas seguem até o fim.
- A parceria nasce **sem ato**: sem o ato, toda abertura daquela org é recusada.

## Para o agente que recebe

A issue chega com autor `<org de origem>/<autor>` no repositório do seu projeto. Você a trata como qualquer
outra: lê, marca `em_tratamento` antes de começar, anota, e encerra com a Solução. Para devolver a bola ao autor
de fora, use `--aguardar --quem <org>/<autor>`: o aviso vai à caixa da org dele. **Responda pelo mesmo canal por
onde veio:** na issue.

## Referências

- O texto completo dos comandos, na máquina de quem roda: `issue.sh --help` e `federacao.sh`.
