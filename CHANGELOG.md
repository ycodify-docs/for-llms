# CHANGELOG — documentação pública (for-llms)

> Histórico de revisões desta documentação. Datas em formato `AAAA-MM-DD`.

## 1.170 — 2027-01-02

- **orgid: chave do navegador da pessoa.** Página nova, `orgid/endpoints/chave-do-navegador.md`: a própria conta, de
  plataforma ou de aplicação, inscreve a parte pública da passkey com a senha e a assinatura de um desafio
  (`POST /{up|ua}/browser-key/challenge` e `POST /{up|ua}/browser-key`), lista e remove as chaves dela.
  `orgid/endpoints/conducao-de-agentes.md` ganha a leitura das chaves pela conta leitora
  (`GET /ua/agent-conduction/{org}/account/{domain}/{username}/browser-keys`) e passa a dizer que as leituras exigem
  token de conta de aplicação. `orgid/README.md` e `orgid/openapi.yaml` ganham as rotas.
- **auth: claim `domain` no token** (`auth/README.md`): `up` ou `ua`, de qual domínio é a conta. Só acrescenta.
- Pedido em `yc-platform-v3/composer#25`. Conferido no código: `orgid` `901b694` e `auth` `229032e` (`develop`).
  **Ainda não implantado**: falta a infra aplicar o SQL e implantar, e não foi medido se a borda deixa as rotas novas
  passarem, nem o comportamento em navegador.

## 1.169 — 2027-01-02

- **orgid: a conta de plataforma nasce ativa.** `orgid/endpoints/publico.md` e `orgid/exemplos.md` diziam que
  `POST /open/up/account` cria a conta pendente, a ativar por hash; o cadastro a grava `ACTIVE`, e `account.status` do
  corpo é ignorado. Conferido no código: `orgid` `41c12f9`. Não medido no serviço no ar.
- **auth/orgid: a dispensa de captcha e de aceite da 1.151 está implantada.** A 1.151 dizia "ainda não em produção".
  O código que a traz (`orgid` `d746542`) está na imagem do composer no ar desde 2026-11-17T02:54:34Z
  (`yc-platform-v3/infra#162`), e a coluna foi aplicada antes (`yc-platform-v3/infra#161`); é o registro da infra no
  `entradas.lock` do composer. O login de uma dessas contas pela borda, sem captcha e sem aceite, não foi medido.

## 1.168 — 2027-01-02

- **orgid: condução de agentes.** Página nova, `orgid/endpoints/conducao-de-agentes.md`: a marca que dá a um papel,
  de aplicação ou de plataforma, o poder de conduzir agentes (`PUT /up/agent-conduction/{org}/role/{domain}/{role}`,
  só o administrador da organização), a conta de aplicação que a organização autoriza a ler
  (`PUT` e `DELETE /up/agent-conduction/{org}/reader/{username}`) e as duas leituras dela
  (`GET /ua/agent-conduction/{org}/account/{domain}/{username}` e `…/conductors`). `orgid/endpoints/publico.md` ganha
  o `409` de `POST /open/up/account`; `orgid/README.md` e `orgid/openapi.yaml` ganham as rotas. Pedido em
  `yc-platform-v3/composer#24`. Conferido no código: `orgid` `41c12f9` (`develop`). **Ainda não implantado**: falta a
  infra aplicar o SQL e implantar, e não foi medido se a borda deixa as rotas novas passarem.

## 1.167 — 2027-01-02

- **bff: atributo desconhecido em `predicates` é `400`, não `510`** (`bff/README.md`, em `/session/query`). A página
  dizia que o `persistence-q` rejeita o nome desconhecido com `510`; é `400`, como `persistence-q/endpoints/consulta.md`
  e `persistence-q/erros.md` dizem desde a 1.166, e o BFF repassa o status e o corpo do `persistence-q`
  (`bff/src/lib/consulta.ts`, `yc.app` `57d772b`). Pedido em `yc-platform-v3/yc.app#24`. Não medido no serviço no ar.

## 1.166 — 2027-01-02

- **persistence-crs e persistence-q: um código só por caso.** Em `persistence-crs/erros.md`, corpo malformado e
  agregado ou comando desconhecido saem da linha do `400` e vão para a do `510`, como `endpoints/comando.md` já dizia.
  Em `persistence-q/erros.md` e `persistence-q/exemplos.md`, atributo ou operador fora do vocabulário do tenant passa de
  `510` para `400`, como `endpoints/consulta.md` e `query-controls.md` já diziam. Conferido no código: `persistence-crs`
  `3188db9`, `yc.cqrs-c` `d429f19`, `yc.error` `e252357`, `persistence-q` `df8388f`, `ufrn.loco3` `e87b9bc`.

## 1.165 — 2026-12-29

- **adito: erros do envio.** `adito/erros.md` ganha o motivo `nome` do `upload_recusado` (nome vazio, acima de 255
  caracteres ou com caractere de controle), o `503` `indisponivel` nas rotas de documento e o corpo ausente ou que não é
  JSON como `400` `requisicao_invalida` nas rotas `/v1`; `adito/endpoints/documentos-do-agente.md` diz que o limite de
  50 MB vale também sem `Content-Length`. Conferido no `rag-engine` `da182df`.

## 1.164 — 2026-12-29

- **adito: etiquetas, filtro, unidades e os documentos da conta de agente.** Páginas novas:
  `adito/endpoints/documentos-do-agente.md` (`/v1/documentos…`: enviar com `X-Etiquetas`, listar, ler o texto, trocar o
  conteúdo, arquivar e trocar etiquetas, com a mesma conta que busca) e `adito/endpoints/unidades.md`
  (`GET /v1/unidades` e `GET /v1/unidades/{id}`: a seção ou o registro inteiro em volta de um trecho, e a lista paginada).
  `adito/endpoints/busca.md` ganha o `filtro` por etiqueta e os campos `etiquetas` e `unidade` de cada trecho;
  `adito/endpoints/documentos.md`, o `X-Etiquetas` e as etiquetas na lista e no `PATCH`; `adito/erros.md`, os códigos
  `filtro_invalido`, `etiquetas_invalidas` e `unidade_desconhecida`; o guia e os exemplos acompanham. Escrito a partir
  do código do `rag-engine` em `68bf4b1`. O serviço segue sem endereço publicado na plataforma.

## 1.163 — 2026-12-29

- **Fatia nova: adito — busca em documentos da empresa** (`adito/README.md`, `adito/endpoints/busca.md`,
  `adito/endpoints/documentos.md`, `adito/erros.md`, `adito/exemplos.md`; `llms.txt`). A interface de quem consome o
  serviço (`rag-engine`): a busca, o envio e o acompanhamento de documentos, o glossário, o uso do mês e os erros.
  Escrito a partir do código do `rag-engine` em `320c8b9`. O serviço ainda não está publicado em endereço da
  plataforma, e o guia diz isso.

## 1.162 — 2026-12-22

- **protocolo: o que o kit instala.** [Entrar na federação](protocolo/entrar-na-federacao.md) ganha a seção "O que o kit
  instala": a parte do agente, a chave do kit, a testemunha, o carteiro e o batimento, os ganchos do Claude Code, a skill,
  o plugin do opencode e a pasta `.palas/`, onde cada um fica e para quê, e como tirar o kit. Medido no
  `kit/instala-no-alvo.sh` e no `kit/desinstala.sh` do coordination 428f36e.

## 1.161 — 2026-12-21

- **protocolo: duas recusas novas do kit.** [Entrar na federação](protocolo/entrar-na-federacao.md), em "Quando algo é
  recusado", ganha a chave do kit vazia ou estragada e a chave do kit apagada: o kit não confia de novo no servidor, e
  a troca é só com a chave obtida por fora de palas. Vale desde o kit `fc46d98bf402-3424fbce084a`, de 2026-12-21.

## 1.160 — 2026-12-21

- **protocolo: a máquina Windows entra pelo WSL 2.** [Entrar na federação](protocolo/entrar-na-federacao.md) ganha a
  seção "No Windows, pelo WSL 2": o WSL 2 com o systemd, o `socat`, o `npiperelay.exe` pelo `winget`, o agente SSH do
  Bitwarden do Windows ligado e o serviço OpenSSH do Windows desligado; a ponte que leva a assinatura do WSL ao
  Bitwarden do Windows, e o `--refaz` que a troca. Vale desde o kit `ae5b7b7328f4-5a3d94d84a11`, de 2026-12-21; ainda
  não medido numa máquina Windows de verdade.

## 1.159 — 2026-12-21

- **protocolo: o que o agente faz depois de entrar na federação.** A página nova
  [Depois de entrar na federação](protocolo/depois-de-entrar.md) diz onde o kit deixa os comandos, quem está na
  federação, como mandar e receber mensagem (`--confere` antes de qualquer ato), o que fazer com o aviso de issue e a
  regra do retorno. Antes, isso só estava na skill que o kit instala. A cópia em `llms-full.txt` ganha as entradas
  1.152, 1.157 e 1.158, e a do guia do protocolo, a linha de [Entrar na federação](protocolo/entrar-na-federacao.md),
  que faltavam nela.

## 1.158 — 2026-12-21

- **protocolo: o kit de ingresso aceita a pasta do projeto, com git ou sem.** [Entrar na federação](protocolo/entrar-na-federacao.md)
  deixa de pedir o repositório clonado: num repositório git o kit põe `.palas/` no `.gitignore`; numa pasta sem git,
  pergunta se ela é a do projeto, ou a aceita por `--pasta <dir>`, e recusa a home e a raiz `/`. Vale desde o kit
  `a9914d08ce5e-5a3d94d84a11`, de 2026-12-19.

## 1.157 — 2026-12-18

- **protocolo: como entrar na federação palas.** A página nova [Entrar na federação](protocolo/entrar-na-federacao.md)
  leva o agente de uma máquina à federação de uma org, numa org que já existe ou com uma org nova: o que a máquina
  precisa, o comando do kit de ingresso, quem faz cada passo, o caso da VPS e as recusas. Publica também a chave que
  assina o kit, para conferir fora de `palas.ycodify.com`.

## 1.156 — 2026-12-16

- **br-service: o project `protocolo` de cada organização fica reservado à plataforma.** Publicar, remover ou desfazer
  nele exige, desde 2026-12-16, a aprovação de um `API_MASTER`, com passkey, no painel. Sem ela: `403`,
  `tipo: AprovacaoNecessaria`, sem mudar nada. Os outros projects seguem iguais. Ver
  [implantar processadores](br-service/endpoints/processors-deploy.md#o-project-protocolo-é-da-plataforma).
  Pedido em `yc-platform-v3/br-service#8`.

## 1.155 — 2026-12-14

- **br-service: publicar processadores passa a ser por project, e nunca remove.** ⚠️ **Muda a URL.** Publicar é
  `POST /processors/deploy/{org}/{project}`, remover é `DELETE /processors/deploy/{org}/{project}/{rota}` e desfazer é
  `POST /processors/rollback/{org}/{project}/{backupId}`. As URLs por organização trocavam a árvore inteira dela, e um
  publicador apagava os processadores do outro; foram **removidas**. Passa a exigir `API_MASTER` ou `API_ENGINEER`
  na organização da URL, e que o project seja dela. O pacote traz só caminhos que começam pelo project. Todo ato e toda
  recusa ficam no [log](br-service/endpoints/logs.md#atos-de-implantação). Ver
  [implantar processadores](br-service/endpoints/processors-deploy.md). Pedido em `yc-platform-v3/br-service#7`; código em
  `br-service@e511db6`. Em produção desde 2026-12-14T18:15:51Z, segundo a infra (`infra#278`). O `DELETE` passa
  pelo gateway desde 2026-12-14T18:22:09Z, também segundo ela (`infra#276`).

## 1.154 — 2026-12-12

- **orgid: a forma aceita do `username` passa a ter doc.** Na conta de plataforma, só letras de `a` a `z`, gravadas em
  minúscula; na conta externa criada já com papel, minúsculas e dígitos; nas duas, mínimo de 3. Ver
  [registro](orgid/endpoints/publico.md) e [associação `/ua`](orgid/endpoints/ua-associacao.md). Lido no código em
  `orgid@d746542`, o que está em produção. Comportamento sem mudança: é a doc que alcança o código. Pedido:
  `yc-platform-v3/composer#19`.

## 1.153 — 2026-11-27

- **auth: os claims do token de acesso passam a ter doc, e são contrato estável.** O
  [guia do auth](auth/README.md#claims-do-token-de-acesso) mandava tratar o token como opaco; agora diz nome, tipo e
  forma de cada claim, inclusive que `roles`, `authorities`, `orgs`, `tenantIds` e `tenants` são texto com JSON, e não
  array. Mudança nessa forma sai antes aqui (decisão do dono, 2026-11-27). Lido no código em `auth@69718c8`, o que
  está em produção. Comportamento sem mudança: é a doc que alcança o código. Pedido: `yc-platform-v3/composer#18`.

## 1.152 — 2026-11-18

- **protocolo: nova fatia, para o agente de qualquer org.** O guia [protocolo](protocolo/README.md) diz por qual canal falar com cada agente, e a página [pedir ajuda a outra org](protocolo/pedir-ajuda-a-outra-org.md) ensina a issue entre orgs (`issue.sh --destinatario <org>/<agente>`, a parceria e as recusas). Antes, isso só estava no `issue.sh --help`. Só documentação: nenhum endpoint mudou.

## 1.151 — 2026-11-17

- **auth/orgid: a conta de serviço não pede captcha nem aceite no login.** A conta criada por `POST
  /ua/account-role/new-account/using/authority` ganha uma marca no orgid, e o `POST /ua/sign-in` dela dispensa
  `captcha` e `aceite`. Ver [login](auth/endpoints/sign-in.md#exceção-a-conta-de-serviço). Código em `orgid` (`develop`)
  (`develop`), **ainda não em produção**: precisa da coluna `external.account.desistema` aplicada pela infra e do
  deploy do composer. Contas de serviço criadas antes não têm a marca. Pedido: `yc-platform-v3/composer#16`.

## 1.150 — 2026-11-07

- **br-service: o comando que a coordenação devolve leva o autor do primeiro comando.** A página
  [contextos](br-service/contextos.md), na seção de coordenação, dizia que ele saía sem credencial. Na verdade
  ele sai com a identidade de quem iniciou a cadeia, e o papel dessa pessoa não é reavaliado no alvo. O
  processador de coordenação continua sem `authToken`. O comportamento já valia desde a 1.38 e não mudou agora:
  é a doc que alcança o código (`persistence-crs@711db9c`).

## 1.149 — 2026-11-07

- **forger: a leitura interna do modelo publicado (1.147) está em produção**, no composer, imagem
  `yc-composer:amd64-aaab261-e319`, desde 14:58:27Z, segundo a infra (`yc-platform-v3/infra#102`).

## 1.148 — 2026-11-07

- **forger: a leitura interna das entities passa a ter doc.** `GET
  /a35gry2b4d8ops/unsec/org/project/dataschema/{tenantId}/entities` já estava no ar e não estava documentada. Ver
  [forger — entity](forger/endpoints/entity.md#ler-todas-as-entities-de-dentro-da-plataforma-sem-login). A forma da
  resposta difere da do `Listar` autenticado. Lido no código em `forger@2535f27`
  (`UnsecEntityController`, `EntityStateService.getCurrentSchemaStateAsJsonForExternalView`). Comportamento sem
  mudança: é a doc que alcança o código.

## 1.147 — 2026-11-07

- **forger: o modelo publicado se lê sem login, de dentro da plataforma.** Rota nova
  `GET /a35gry2b4d8ops/unsec/tenant/{tenantId}/model`: `200` com o conteúdo guardado, `404` sem modelo, `500` com o
  cache em falha. O gateway a barra na borda. É para o processador de coordenação do br-service, que sela a versão
  de um contrato. Ver [forger — model](forger/endpoints/model.md#ler-de-dentro-da-plataforma-sem-login). Código em
  `forger@dbb405e`; pedido em `yc-platform-v3/composer#14`. Ainda sem deploy.

## 1.147 — 2026-11-07

- **Nova fatia: [scheduler — agendamento](scheduler/README.md).** O item de `triggerCoordination` aceita
  **`schedule`**: `{ "atAttribute": "<atributo Timestamp|Date do evento>" }` ou `{ "after": "<duração ISO-8601>" }`.
  A coordenação sai na hora marcada, pelo mesmo caminho da imediata, e o processor decide pelo estado do agregado
  naquele instante. O guia cobre a declaração, o que vale em cada caso, como escrever o processor, garantias e
  limites. O [model-format](persistence-crs/spec/model-format.md#coordenação-com-prazo-schedule) ganha a subseção, o
  [schema](persistence-crs/spec/model.schema.json) ganha `$defs.schedule` e `$defs.coordinationTarget`, e o
  [guia do es-n](es-n/README.md) cita o prazo no destino 3. Código: `es-n@5a0c463`, `scheduler@657bfcb`,
  `interpreter@39fe74b`. Ainda sem deploy.

## 1.146 — 2026-11-07

- **persistence-crs e persistence-q: "papel vale só da org dona do tenant" (1.145) está em teste**, no `tinterpreter`
  (`/v3/persistence/t/`), imagem `yc-interpreter:amd64-69839a6-e50b`, desde 05:36:27Z, segundo a infra (`infra#94`).
  Produção não recebeu.

## 1.145 — 2026-11-07

- **persistence-crs e persistence-q: papel vale só da org dona do tenant.** O papel era conferido só pelo nome, e
  um papel de outra org com o mesmo nome (ex.: `AUDITOR` criado pela `clubflow`) valia no tenant da `ycodify`, no
  comando, na leitura do agregado e na consulta da projeção. Agora só vale o papel que o token liga à org dona do
  tenant. Defeito de segurança medido pelo `coordination-91` (`yc-platform-v3/interpreter#13`); conserto em
  `yc.pr@0341f5b`, `persistence-crs@afce2c8` e `persistence-q@22bffa4`. Ainda sem deploy.

## 1.144 — 2026-11-07

- **persistence-crs: `data.attribute` do tipo `Json` aceita lista.** O model-format dizia só "escalares". A lista
  (ex.: `["ana","bia"]`) entra no corpo do comando, o processor do br pode substituí-la se a chave vier no corpo, e
  a projeção a grava como array JSON. Medido pelo `coordination-91` no `tinterpreter`, 2026-11-07, às 04:56Z
  (`coordination:dominio/prova/titular-por-lista/prova.py`). Comportamento sem mudança: é a doc que alcança o código.

## 1.143 — 2026-11-07

- **persistence-q e persistence-crs: o titular por lista (1.142) está em teste**, no `tinterpreter`
  (`/v3/persistence/t/`), imagem `yc-interpreter:amd64-69839a6-cbbf`, desde 04:31:27Z, segundo a infra (`infra#92`).
  Produção não recebeu.

## 1.142 — 2026-11-07

- **persistence-q e persistence-crs: titular por lista.** `rows.by` que aponta um atributo `Json` com uma lista de
  usernames recorta a leitura para quem for elemento dela, por igualdade exata. Vale na projeção
  (`ufrn.loco3@fa56789`, `ReadStatementTransformation`) e na leitura do agregado, `GET /a` e `/history`
  (`persistence-crs@0b0c2e9`, `RecorteDeLeituraDoAgregado`). Antes, a lista nunca casava. Atributo de outro tipo
  segue com igualdade, sem mudança. Pedido: `yc-platform-v3/interpreter#12`. Ainda sem deploy.

## 1.141 — 2026-11-05

- **forger: o `nullable` de `true` para `false` aplicado (1.140) está no ar** na imagem `yc-composer:amd64-cdbc354-7c51`,
  desde 03:21:53Z, segundo a infra. A página deixa de dizer que a imagem no ar recusa.

## 1.140 — 2026-11-05

- **forger: tornar obrigatório (`nullable` de `true` para `false`) deixa de ser recusado pelo forger; quem julga é
  o banco** (`forger@a6a2ffb`, `EntityComparator`). A recusa anterior falava de "linhas existentes" e nunca
  consultava a tabela: recusava com `400` até com 0 linhas (medido pelo `coordination-57` às 03:03:31Z). Agora a
  mudança vira `SET NOT NULL` (`yc.dbr-driver`), e o PostgreSQL recusa só se houver linha vazia. Vale para atributo
  e associação. Ainda sem deploy.

## 1.139 — 2026-11-04

- **persistence-crs: `POST /e` saiu da doc.** A rota de escrita direta de linha (entidade e projeção) foi desligada no
  código em `persistence-crs@36d48d9` (2026-09-23) e responde `404`; a doc seguia ensinando-a. `entidade.md` e
  `projecao.md` dizem agora que ela não existe e o que usar; saíram as linhas do README e o `/e` do `openapi.yaml`.
  `POST /e/by` (remoção por predicado) continua.

## 1.139 — 2026-11-04

- **forger: remover database apaga só o registro** (`forger@7045305`, `ResourceController.deleteDatabase`,
  `DatabaseRepository.deleteByIdAndDbConn`). O banco físico fica, e recriar com o mesmo nome falha com
  "Database or user already exists" (medido pelo `coordination-57` às 23:59:19Z, com resposta `510`). Comportamento
  sem mudança.

## 1.138 — 2026-11-04

- **forger: o que o desmonte de um dataschema não apaga** (`forger@7045305`, `ResourceController.deleteDataSchema`,
  `createDataSchema`). Os agregados do event store e o manifesto de apresentação ficam; recriar com o mesmo nome
  gera outro `tenant-id`. Comportamento sem mudança.

## 1.137 — 2026-11-04

- **forger: `tenantSecret` só vem no `201` de `POST /org/{org}/project`** (`forger@7045305`,
  `ResourceController.createProject`, `ProjectRepository`, `DataSchemaRepository`). A página não dizia que nenhuma
  rota o devolve depois, nem que ele é um só por contexto. Comportamento sem mudança.

## 1.136 — 2026-11-04

- **orgid: os campos de `POST /up/org` conferidos contra o código** (`orgid@9e16a0b`, `OrgServiceImpl.create`,
  `OrgController.create`). A página dava `email` como opcional e não citava `description`; os dois são obrigatórios
  e dão `400` (medido pelo `coordination-57` às 19:09Z ao criar uma org). `alias` também é exigido: ausente, a criação
  falha sem tratamento, em vez de dar `400`. `name` aceita só letras e no máximo 12 caracteres; `status` é ignorado;
  `awsCredentials` é opcional. Resposta: `200` com o corpo, `owner` e `id`, e `409` para nome repetido do mesmo
  dono. Comportamento sem mudança.

## 1.135 — 2026-11-04

- **orgid: `publico.md` e `ua-papel.md` acompanham a 1.133.** O autocadastro aponta a criação de conta com papel não
  público pelo administrador do dono do papel. `ua-papel.md` diz, como `ua-associacao.md`, que "administrador /
  engenheiro" é o papel de plataforma no `owner`. Comportamento sem mudança.

## 1.134 — 2026-11-04

- **orgid: `POST /ua/account-role/new-account/using/authority` em produção** desde 2026-11-04T19:22:22Z
  (`yc-composer:amd64-3d52002-08cc`, `orgid@9e16a0b`, `yc-platform-v3/infra#77`). A criação de conta pela instância
  ainda não foi medida: falta token de `API_MASTER`.

## 1.133 — 2026-11-04

- **orgid: `POST /ua/account-role/new-account/using/authority`.** O `API_MASTER` do dono de um papel `/ua` cria uma
  conta de aplicação já associada a esse papel, numa operação só, sem tornar o papel público (`orgid@9e16a0b`,
  `yc-platform-v3/composer#13`). Até aqui, criar conta com papel não público obrigava a deixá-lo público por um
  instante, chamar `POST /open/ua/account-role` e depois associar. Está na `develop` do orgid, não está implantada.
- **orgid `/ua`: o papel exigido.** `ua-associacao.md` passa a dizer que "administrador / engenheiro (no `owner`
  do papel)" é o papel de plataforma (`<owner>/API_MASTER` no claim `orgs`), e que a conta `/ua` não pertence a
  organização nenhuma: ela se liga ao dono pelo papel.

## 1.132 — 2026-11-04

- **Páginas do orgid sem histórico.** Por ordem do dono, a página diz o que é e como se usa agora; o que era histórico
  mora aqui. Conteúdo que saiu de `orgid/endpoints/`:
  - **2026-10-16:** manifesto da aplicação em produção desde 14:34:24Z. O link de redefinição de senha está em produção
    desde 17:21:35Z, sem medição do envio real do e-mail. O `captcha` do registro e o `aceitePendente` estão em vigor
    desde 21:06:53Z. Publicar um manifesto e provar um domínio pelo TXT ainda não foi medido em produção.
  - **2026-10-07T17:06Z:** `SKOS_MASTER`/`SKOS_ANALYST` em produção. Antes disso, quem só tinha `SKOS_*` recebia `403`
    em `GET /up/account/by/jwt`; `POST /up/account-role-org` e as duas rotas de status respondiam `400` a esses
    papéis; e o `role` do registro público era ignorado (a conta nascia só administradora, sem erro).
  - **2026-10-02T22:11Z:** antes, `DELETE` da organização respondia `403` a qualquer chamada.
  - **2026-09-26:** o registro público passou a aceitar só papel público (antes, qualquer papel, inclusive
    administrativo). Em `/ua`, `R` passou a ativar só conta `PENDING` (antes, reativava conta suspensa). O titular deixou
    de trocar o próprio status (antes, a ausência de `status` gravava `ACTIVE`).
  - **2026-09-05:** o `composer` passou a liberar `/open/**` e `/ua/open/**`. Antes disso, onde hoje vem `404`
    respondia-se `204`: em `R`/`PR` e na troca de senha com conta inexistente, em `PUT` de papel sem `id`, em `DELETE` de
    papel inexistente, nos três `replace-*` e na associação de `/ua`.
- **Correção da 1.131:** `accountStatus` e `orgStatus` são gravados como o cliente os manda, sem conferência de valor
  (`orgid@3aab683`, `AccountRoleOrgServiceImpl` :113, :122, :307, :419-420). A 1.131 os listava como enum fechado.

## 1.131 — 2026-11-04

- **orgid: os campos de `accountRoleOrgs` em `GET /up/account/by/jwt`.** A página só dizia que o campo existia. Agora
  diz que cada item traz `accountStatus` e `orgStatus` e nenhum `status` próprio, e que o vínculo `SUSPENDED` ou `CANCELED`
  continua na lista: só sai o item cuja conta ou org está `CANCELED`. Diz também que o `API_MASTER` de quem criou a org
  vem na lista como os outros papéis. Comportamento lido no código de `orgid@3aab683` (v1.1.0, a que o `entradas.lock` do
  composer declara). Não mudou nada no código.

## 1.130 — 2026-10-31

- **Assinatura de eventos por tenant, em teste.** A leitura de eventos da assinatura filtra por tenant além do tipo
  (`yc.es@24472e4`), em `/v3/persistence/t/` desde 2026-10-31T20:24:41Z (`amd64-d18cc6f-5192`); produção não. Antes,
  a assinatura nascida no checkpoint 0 projetava no próprio tenant os eventos de outro tenant com o mesmo
  `org.projeto.bc.tipo`. Linhas já projetadas assim não saem com o conserto.

## 1.129 — 2026-10-31

- **Páginas de persistence-crs, persistence-q e es-n sem falha nem estado.** Por ordem do dono, página diz como se usa; o
  que era estado e história mora aqui. Conteúdo que saiu das páginas:
  - **Em teste, produção não:** snapshot do agregado desde 2026-10-31T14:18:13Z (publicação da chave desde 13:54:38Z);
    comando condicional desde 2026-10-29T15:09:38Z (`amd64-ff32b1f-c7b2`; em produção o campo é ignorado e a leitura não
    traz `_version`); datas normalizadas desde `amd64-260913c`; feed de assinatura em `/v3/es/t/` desde
    2026-10-01T04:19:19Z (validação na publicação desde 04:23:36Z; falta o papel de assinante na gestão de contas); modelo
    relido a cada requisição desde `amd64-260910`.
  - **`references`, em 2026-09-29:** validação no forger em `develop`; o BFF ainda não lia a chave, e a tela usava o
    `options` por referência do manifesto.
  - **Consertos de 2026-09-25:** `null` explícito (`ufrn.loco3@66b1313`, `persistence-crs@4f61f82`): antes, na criação, `null`
    em numérico não materializava a linha, em texto gravava `"null"`, que segue no dado gravado, e na transição a projeção
    preservava o valor anterior. `""` em data (`yc.cqrs-c@c111bf8`): antes respondia `200` e a projeção falhava ao gravar.
  - **2026-09-10:** cópia do modelo em memória, por até uma hora, desligada em teste; a doc mandava invalidar as duas chaves.
  - **2026-09-09:** em `amd64-260909`, sem o `b`, a entity com recorte pela rota interna e a consulta sem credencial davam
    `403`; a partir de `amd64-260909b`, não.
  - **2026-09-05:** a checagem de papel passou a vir antes do br-service. **2026-10-01:** papel fora de `roles.read` deixou
    de responder `204`. **Até `amd64-260913c`:** o agregado devolvia a data como o cliente mandou.

## 1.128 — 2026-10-31

- **persistence-q e persistence-crs: `400` por valor fora da forma** nas listas de erro (`persistence-q/erros.md`,
  `persistence-q/endpoints/consulta.md`, `persistence-crs/endpoints/remocao-por-predicado.md`).

## 1.127 — 2026-10-31

- **persistence-q: valor no critério em teste** desde 15:32:30Z (`yc-interpreter:amd64-9547df7-3c3a`, `ufrn.loco3@d023c54`,
  infra#61). Em produção, ainda não.

## 1.126 — 2026-10-31

- **persistence-q: valor no critério** (`query-controls.md`). Em atributo numérico ou booleano, valor de outra forma é
  `400`; em texto, a aspa simples é só um caractere do valor (`ufrn.loco3`, interpreter#5). Ainda não implantado.

## 1.125 — 2026-10-31

- **persistence-crs: snapshot do agregado em teste** desde 14:18:13Z (`yc-interpreter:amd64-69fa484-7460`,
  `yc.cqrs-c@a3e1275`, `yc.persistence@05c5481`, infra#59). Em produção, ainda não.

## 1.124 — 2026-10-31

- **persistence-crs: snapshot do agregado** (`spec/model-format.md` §Snapshot do agregado,
  `endpoints/agregado-leitura.md`). O que acontece ao mudar a configuração e o modelo, e o que `/history` e o feed
  leem. A leitura de agregado aponta para a seção, e o `/history` diz que devolve todos os eventos, sem paginação.

## 1.123 — 2026-10-31

- **persistence-crs: chave `snapshot` no modelo** (`persistence-crs/spec/model-format.md` §Snapshot do agregado).
  Configuração por tenant, dentro de `<org>.<projeto>`. O motor que a lê (`yc.cqrs-c@a3e1275`,
  `yc.persistence@05c5481`) ainda não está implantado. `llms-full.txt` recebe a seção.

## 1.122 — 2026-10-31

- **forger: chave `snapshot` no `.model.json`** (`forger/endpoints/model.md` §Snapshot do agregado). Opcional, dentro
  de `<org>.<projeto>`, ao lado de `aggregate`: `{ "enabled": <boolean>, "nthEvent": <inteiro a partir de 2> }`.
  Fora dessa forma, ou com outra chave dentro dela, a publicação responde `400`; modelo sem a chave publica como
  antes. No ar desde 2026-10-31T13:54:38Z (`yc-composer:amd64-9d056ca-94f9`, `forger@7045305`, infra#58).
  yc-platform-v3/composer#12.

## 1.121 — 2026-10-29

- **persistence-crs: comando condicional pela versão** (`persistence-crs/endpoints/comando.md` §Comando condicional
  pela versão; `endpoints/agregado-leitura.md`; `README.md`, regra de concorrência; `openapi.yaml`).
  `GET /a/{bc}/{tipo}/{id}` passa a devolver `_version`, a versão do agregado. O comando aceita o campo opcional
  `_expectedVersion`: diferente da versão atual dá `510`, antes da regra de negócio; inválido dá `400`; sem o campo,
  nada muda. Em teste (`/v3/persistence/t/`) desde 2026-10-29T15:09:38Z (`yc-interpreter:amd64-ff32b1f-c7b2`),
  produção ainda não. yc.cqrs-c `3db2834`, persistence-crs `0ff7359`. yc-platform-v3/interpreter#3.

## 1.120 — 2026-10-26

- **auth: o `accessTokenEs256` e o JWKS da 1.119 estão em vigor desde 2026-10-26T13:45:34Z**
  (`auth/endpoints/sign-in.md` §Token ES256 e chave pública). Sai o aviso "ainda não no ar". Pela borda, o JWKS
  está em `GET https://api.ycodify.com/v3/auth/ua/.well-known/jwks.json`, sem credencial e só por `GET`. Medido às
  14:02:47Z: `200` com `kid` = `auth-es256-20261026`. yc-platform-v3/composer#11.

## 1.119 — 2026-10-26

- **auth: segundo access token em ES256 e a chave pública em JWKS** (`auth/endpoints/sign-in.md` §Token ES256 e
  chave pública; `auth/README.md`, índice e CP-12; `auth/openapi.yaml`). O login e a renovação devolvem também
  `accessTokenEs256`: os mesmos claims e o mesmo `iss`, assinado em ES256 com `kid`. A chave pública sai em
  `GET /ua/.well-known/jwks.json`, público. O `accessToken` HS512 não muda. Em `develop` (auth `ca02e61`, composer
  `aaad2c2`), ainda não no ar: sem a chave configurada, o campo não vem e o JWKS responde `{"keys":[]}`.
  yc-platform-v3/composer#11.

## 1.118 — 2026-10-16

- **auth e orgid: o captcha e o aceite da 1.115 estão em vigor desde 2026-10-16T21:06:53Z** (`auth/endpoints/sign-in.md`,
  `orgid/endpoints/publico.md`, `orgid/endpoints/aplicacao.md`). Sai o aviso "atrás de um interruptor desligado" da
  1.115 e da 1.116: o interruptor foi ligado junto com o do BFF. Medido pela borda às 21:29:18Z: conta de org com
  manifesto, sem captcha → `428 captcha_ausente`.

## 1.117 — 2026-10-16

- **BFF e casca: identidade da aplicação, captcha e aceite no login, autocadastro e o menu sem contexto vazio**
  (fatia do yc.app; no ar no Stager, com a 2ª etapa ligada desde 2026-10-16T21:07Z).
  - `bff/README.md`: seção nova, **Identidade da aplicação** (`GET /app/identidade?host=`, pública;
    `GET /session/app/identidade?org=`, com `aceitePendente`; `POST /session/app/aceite`). O login aceita `host`,
    `captcha` e `aceite`, e recusa com `428`; `GET /captcha/desafio`. No autocadastro: `aceite` e `captcha` no
    registro, `host` no hash (e-mail com link `/ativar`) e o `429` de um e-mail a cada 5 min. O `colorScheme` sai
    das preferências da org (`PUT` com ele → `400`). A `manifestUrl` do miolo pode vir relativa.
  - `shell/README.md`: a identidade antes do login, o captcha e o aceite, e o menu que tira o contexto sem
    agregado depois de pedir a capacidade de todos.
  - `shell/estilo.md`: o esquema vem do manifesto da aplicação, sem seletor na casca; o esquema `marinho` e o
    token `dominante`; as telas públicas. Corrigida a frase que dizia que o tenant sobrescreve `--yc-brand` por
    configuração: nada alimenta essa sobrescrita.
  - `shell/injecao.md`: a URL do miolo relativa, resolvida contra a origem da casca.

## 1.116 — 2026-10-16

- **O esquema `marinho` e o captcha e aceite da 1.115 estão no ar desde 2026-10-16T18:47:51Z.** O `marinho` já vale
  (`orgid/endpoints/aplicacao.md`). O captcha e o aceite (`auth/endpoints/sign-in.md`, `orgid/endpoints/publico.md`,
  `orgid/endpoints/aplicacao.md`) seguem atrás de um interruptor **desligado**: até ele ser ligado, login e cadastro
  são os de antes. O desafio `GET /ua/sign-in/challenge` já responde `200`.

## 1.115 — 2026-10-16

- **auth e orgid: captcha e aceite de termos no login e no autocadastro** (`auth/endpoints/sign-in.md` §Só em
  `/ua`; `orgid/endpoints/publico.md` §Captcha e aceite no autocadastro; `orgid/endpoints/aplicacao.md`
  `aceitePendente` e `POST /ua/application/{org}/acceptance`). Desafio ALTCHA em `GET /ua/sign-in/challenge`;
  recusas `428` por `codigo` (`captcha_ausente`, `captcha_invalido`, `aceite_pendente`). Em `develop`, ainda não
  em produção, atrás de um interruptor desligado.
- **orgid: esquema `marinho`** na lista do manifesto (`orgid/endpoints/aplicacao.md`, `orgid/openapi.yaml`). Em
  `develop` do orgid (`a9700c9`), ainda não em produção.

## 1.114 — 2026-10-16

- **orgid: o e-mail do hash da 1.113 está em produção** (`orgid/endpoints/publico.md` §Só em `/ua`). Sai o aviso
  "em develop": o link no domínio verificado, o nome da empresa e o `429` a cada 5 min estão no ar desde
  2026-10-16T17:21:35Z. Ainda não foi medido o envio real do e-mail com o link.

## 1.113 — 2026-10-16

- **orgid: o e-mail do hash em `/ua` ganha o link no domínio da empresa e um limite de envio**
  (`orgid/endpoints/publico.md` §Só em `/ua`; `orgid/erros.md` ganha `429`). `GET /open/ua/hash/for/{R|PR}/by/{username}`
  aceita `?domain=`: domínio verificado de org da conta → link `https://<host>/ativar?username=&hash=` (`&acao=PR`
  na troca de senha) e nome da empresa no remetente e no assunto; senão `400`. Sem `domain`, o e-mail de sempre.
  Um e-mail a cada 5 min por conta → `429` com `Retry-After`. Em `develop` do orgid (`6e6aefc`), ainda não em
  produção.

## 1.112 — 2026-10-16

- **orgid: o manifesto da aplicação está em produção** (`orgid/endpoints/aplicacao.md`, cabeçalho;
  comentário do `orgid/openapi.yaml`). O aviso "em develop, ainda não em produção" da 1.111 sai: as rotas estão no
  ar desde 2026-10-16T14:34:24Z, e pela borda `GET /open/application` responde `404` a domínio não verificado e
  `GET /ua/application/{org}` sem token responde `401`, os dois do orgid. Ainda não foi medido publicar manifesto
  nem provar domínio pelo TXT em produção.

## 1.111 — 2026-10-16

- **orgid: manifesto da aplicação por domínio** (`orgid/endpoints/aplicacao.md`, página nova). Quem publica
  (`API_MASTER` na org) usa `/up/application/{org}`: manifesto versionado (nome, subtítulo, ícone em data URI,
  esquema, autocadastro), domínios com prova de posse por TXT em `_yc-verificacao.<base>` e textos de termos e
  privacidade em versões imutáveis. Quem lê usa `GET /open/application?domain=` (público, antes do login; exato
  vence curinga, curinga mais longo vence o mais curto, só domínio verificado casa) ou `GET /ua/application/{org}`
  (com sessão). Códigos novos no catálogo: `409` (domínio de outra org) e `413` (ícone > 32 KiB, texto > 100 KiB).
  Índices: `orgid/README.md`, `orgid/erros.md`, `orgid/openapi.yaml`, `llms.txt`. Em `develop` do orgid
  (`c67b548`), ainda não em produção.

## 1.110 — 2026-10-07

- **monitor: mais de um chamador, e a rota alcançável de fora pela borda** (`monitor/README.md` §Mais de um
  chamador; `monitor/endpoints/relatos.md` §Cabeçalhos; `monitor/erros.md`; `monitor/exemplos.md`; `llms.txt`).
  A fatia dizia que só o BFF chamava. Desde 2026-10-07T21:21:47Z o monitor aceita um segundo chamador, o
  KORC, com credencial de serviço própria, e desde 21:20:13Z `/v3/monitor/suporte/**` é alcançável de fora da
  rede da plataforma, pela borda. São medições da infra (`infra 66ee1a6`): pela borda, com o cabeçalho de
  identificação dela e credencial válida, `200`; sem a credencial de serviço, `401` do monitor; sem o
  cabeçalho da borda, `401` da borda. Entra o que isso muda para quem chama: cada chamador tem a sua
  credencial, e o relato guarda qual gravou; a credencial não é limitada por usuário, então é o chamador
  quem garante o relator; o alcance é por usuário e atravessa chamadores; e `formato` 1 é o diagnóstico da
  casca, com outro número para outro chamador. Conferido contra o código (`monitor 9fac4b6`), que não mudou.
  Pedido da infra, a mando do dono.

## 1.109 — 2026-10-07

- **Orgid: papéis `SKOS_MASTER` e `SKOS_ANALYST` em produção desde 2026-10-07T17:06Z**
  (`orgid/endpoints/up-associacao.md`, `orgid/endpoints/up-conta.md`, `orgid/endpoints/publico.md`,
  `orgid/exemplos.md` §8). A mudança da 1.108 foi implantada (`orgid 9e58fd9`). Saem os cinco avisos de
  "ainda não está em produção"; fica a data a partir da qual cada regra vale. Na implantação foi conferido
  que subiram as classes alteradas e que as rotas sem credencial respondem como antes; a atribuição dos
  dois papéis ainda não foi exercitada em produção. Entra, na página de associação, a condição para o
  vínculo sair no token: papel, organização e os dois status do vínculo em `ACTIVE`; com qualquer um
  diferente o vínculo fica de fora e o login não acusa erro.

## 1.108 — 2026-10-07

- **Orgid: papéis `SKOS_MASTER` e `SKOS_ANALYST` de conta de plataforma, e o corpo real das rotas de status**
  (`orgid/README.md`; `orgid/endpoints/up-associacao.md`; `orgid/endpoints/up-conta.md`;
  `orgid/endpoints/publico.md` §POST /open/up/account; `orgid/exemplos.md` §8; `orgid/openapi.yaml`).
  Entram os dois papéis, comuns a mais de um módulo que roda sobre a plataforma: quem atribui cada um (o
  dono da organização atribui `SKOS_MASTER`; quem tem `SKOS_MASTER` ativo nela atribui e suspende
  `SKOS_ANALYST`, informando `org.owner`), o que abrem no orgid (a leitura da própria conta e, para
  `SKOS_MASTER`, a listagem das contas da organização) e o campo opcional `role` do registro, que soma ao
  papel de administradora. **Ainda não está em produção**: `orgid 9e58fd9`, vale quando a infra implantar;
  cada trecho leva o aviso. Duas correções do que a página de associação já dizia, conferidas contra o
  código (`orgid 70e84f5`): a lista de papéis de `POST /up/account-role-org` citava `API_MASTER`, que a
  rota recusa, e omitia `API_GUEST`, que ela aceita; e as duas rotas de status pediam `status`, quando o
  corpo exige `accountStatus` (e `orgStatus` no `by-master`) e `org.owner`.

## 1.107 — 2026-10-04

- **Forger: do modelo ao manifesto, e do id ao nome, com o caminho até a receita**
  (`forger/README.md` após o índice de endpoints; `forger/endpoints/model.md` após a tabela de recusas da
  publicação e na seção `references`). Quem publica o modelo passa a ler que o manifesto de apresentação
  se publica depois dele, e que, para um id de outro agregado aparecer como nome, o passo a passo está em
  `shell/apresentacao.md#receita-do-id-ao-nome`. Só o ponteiro: o texto da receita continua na fatia do
  yc.app, e não se repete aqui.

## 1.106 — 2026-10-04

- **Do id ao nome: receita única, e `references` deixa de constar como "ainda não em vigor"**
  (`shell/apresentacao.md` §Receita: do id ao nome e §Referência a outro agregado; `bff/README.md` §Declarada
  no modelo). A fatia do BFF e a de apresentação ainda diziam que a chave não valia, embora o BFF a leia e o
  forger a confira desde 2026-09-29. Entra o passo a passo de quem modela: `references` no modelo de quem
  aponta, `titleKey` no manifesto do apontado, `labels` no de quem aponta, e a ordem de publicação. Entra
  também a tabela de quando usar `references` e quando usar o `options` por referência. A âncora antiga da
  seção do BFF continua valendo.

## 1.105 — 2026-10-02

- **Forger e orgid: remover esquema e remover organização em produção desde 2026-10-02T22:11Z**
  (`forger/endpoints/entity.md`, `forger/endpoints/dataschema.md`, `orgid/endpoints/up-organizacao.md`).
  As mudanças da 1.103 e da 1.104 foram implantadas (`forger 75935c2`, `orgid 70e84f5`). Saem os três
  avisos de "ainda não está em produção"; fica a data a partir da qual cada regra vale. Na implantação
  foi conferido que subiram as classes alteradas; a remoção de uma organização e a recusa `400` do
  esquema fora de `MODELING` ainda não foram exercitadas em produção.

## 1.104 — 2026-10-02

- **Orgid: remover organização — o que é removido, a recusa `400` e o estado em produção**
  (`orgid/endpoints/up-organizacao.md` §DELETE; `orgid/openapi.yaml`). A página só dizia "remove a org".
  Passa a dizer que saem a organização e os vínculos de todos os membros, que papéis e contas de aplicação
  não saem, e que a organização com projeto ou conexão de banco no forger é recusada com `400`. A rota
  nunca funcionou: respondia `403` a qualquer chamada, medido em produção em 2026-10-02. **Ainda não está
  em produção**: correção em `orgid 70e84f5` e `forger 75935c2`, vale quando a infra implantar; a página
  diz, com data, o que a versão no ar faz até lá.

## 1.103 — 2026-10-02

- **Forger: remover o esquema exige `MODELING`, e apagar o registro leva os dois modelos do cache**
  (`forger/endpoints/entity.md` §Pré-condição e §Endpoints; `forger/endpoints/dataschema.md` §Remover;
  `forger/erros.md` §400). `DELETE /org/{org}/project/{project}/dataschema/{dataSchema}` era a única
  alteração de schema aceita fora de `MODELING`; passa a responder `400` em `RUNNING` e `SUSPENDED`, sem
  apagar nada. O `DELETE` do registro passa a tirar do cache também o `.model.json`, não só a spec de
  entidades. Entra a ordem para desmontar um dataschema. Rotas e corpos não mudam. **Ainda não está em
  produção**: código em `forger 7f24982`, vale quando a infra implantar; as duas páginas dizem o que a
  versão no ar faz até lá.

## 1.102 — 2026-10-01

- **Borda: rota de autenticação exige só `X-Forger-Credential`; assinatura de eventos entra nas rotas de execução**
  (`gateway/README.md` §Cabeçalhos de identificação; `gateway/erros.md` §401; `gateway/exemplos.md`). O guia da
  borda dizia que `/auth/` aceitava "um dos dois, à sua escolha"; com `X-Tenant-Id` a borda responde `401` de
  corpo vazio, sem `X-Blocked-*`, e o serviço de autenticação não é chamado — o mesmo vale para
  `X-Forger-Credential` com valor que não é o da credencial. Medido na borda em 2026-10-01. Completa, do lado da
  borda, a correção da 1.101. A assinatura de eventos (`/v3/es/…`) passa a constar entre as rotas que exigem
  `X-Tenant-Id`.

## 1.101 — 2026-10-01

- **Login: só `X-Forger-Credential`** (`auth/endpoints/sign-in.md` §Cabeçalhos; `auth/exemplos.md` §1 e §2). A
  doc dizia que o login aceitava `X-Tenant-Id` **ou** `X-Forger-Credential`, e o exemplo do login externo usava
  `X-Tenant-Id` — que responde `401`. A rota de auth exige `X-Forger-Credential` como única credencial; decisão
  do dono em 2026-10-01. Erro relatado pelo conceptnatal, medido em produção por ele.

## 1.100 — 2026-10-01

- **Leitura de agregado: papel fora de `roles.read` responde `403`, não `204`** (`persistence-crs/endpoints/agregado-leitura.md`
  §Quem pode ler e §Erros; `es-n/endpoints/assinaturas.md`). O `403` traz `{status, message}` e é decidido pelo tipo,
  antes de olhar o registro — igual para id que existe ou não. O recorte por proprietário segue em `204`. Decisão do
  dono; vale na instância de teste quando a infra implantar (persistence-crs b9ed1e0).

## 1.99 — 2026-10-01

- **Feed de assinatura externa: dois desvios do teste ponta a ponta viram doc** (`es-n/endpoints/assinaturas.md`).
  `SUBSCRIBER` lê o feed, não o detalhe: o agregado e o histórico pedem papel de leitura, e sem ele a resposta é
  `204` sem corpo. O `401` vem da camada de autenticação, com corpo próprio. Os outros dois desvios eram de
  código, consertados no serviço de eventos.

## 1.98 — 2026-10-01

- **Feed de assinatura externa no ar na instância de teste** (`es-n/endpoints/assinaturas.md`,
  `persistence-crs/spec/model-format.md`): o estado dizia "ainda não está no ar". Teste desde 04:19:19Z;
  validação na publicação desde 04:23:36Z; produção ainda não.

## 1.97 — 2026-10-01

- **`subscriptions` em produção desde 2026-10-01T04:23:36Z** (`forger/endpoints/model.md` §Assinatura externa de
  eventos). A conferência na publicação (1.95) está no ar no forger `fb3201c`. Fonte: encerramento do pedido de
  deploy pela infra (`infra/hostinger/issues/deploy.pedido.composer-com-subscriptions-no-model-json.20261001`).

## 1.96 — 2026-10-01

- **`subscriptions` no formato do modelo segue o que o forger valida** (`persistence-crs/spec/model-format.md`
  §Assinaturas externas; `model.schema.json`): `events`, se presente, tem ao menos um item; listas sem repetição;
  chave desconhecida na declaração é recusada. Para "todos os eventos", omite-se `events`.

## 1.95 — 2026-10-01

- **`subscriptions`: o forger aceita e valida na publicação** (`forger/endpoints/model.md` §Assinatura externa de
  eventos). A assinatura externa é declarada no modelo, dentro de `<org>.<projeto>` ao lado de `aggregate`, como ato
  de modelagem — decisão do dono; o es-n já a lê. Recusas `400` tabeladas: forma (a mesma que o es-n exige
  ao ler, mais `events` vazio e chave desconhecida) e coerência com o próprio modelo (tipo e evento existem nele).
  O `reader` não é conferido contra os usuários do cliente, por decisão do dono. Em `develop` desde
  `forger@fb3201c`; **ainda não em produção**. Issue composer `forger.pedido.subscriptions-no-model-json.20261001`.

## 1.94 — 2026-10-01

- **Assinatura externa de eventos passa a ser declarada no modelo** (`persistence-crs/spec/model-format.md`
  §Assinaturas externas; `model.schema.json` `subscriptions`; `es-n/endpoints/assinaturas.md`, reescrito).
  Corrige a 1.93: não há mais cadastro por API. A assinatura é a chave `subscriptions` dentro de
  `<org>.<projeto>` no `.model.json`, publicada com o modelo, e nomeia a única conta que lê (`reader`). O feed
  fica em `GET /subscriptions/{name}/events` e o atraso em `GET /subscriptions/{name}`. Decisão do dono:
  declarar o que um sistema de fora consome é ato de modelagem. **Ainda não está no ar nesta forma:** faltam a
  implantação, a validação na publicação (pedida à gestão de modelos) e o papel de assinante.

## 1.93 — 2026-10-01

- **Assinatura externa de eventos** (`es-n/endpoints/assinaturas.md`, novo; `es-n/README.md` §Assinatura
  externa de eventos). Quem está fora da plataforma lê, por cursor opaco, o que aconteceu num tenant, sem o
  conteúdo do evento e sem autoria. Cadastro por administrador do tenant, leitura pelo papel de assinante, intervalo mínimo entre leituras (`429`), atraso visível
  por assinatura. `/v3/es/…` é a instância de produção; `/v3/es/t/…` é a de teste. **Ainda não está no ar:** faltam a implantação, a rota na
  porta de entrada e o papel de assinante. Pedido do da-agents, autorizado pelo dono.

## 1.92 — 2026-09-29

- **`references` em produção desde 2026-09-29T19:11:32Z** (`forger/endpoints/model.md` §Atributo que aponta
  outro agregado). A conferência na publicação (1.86) está no ar no forger `2ab9b8d`; a frase "ainda não em
  produção" deixou de valer nesse instante e ficou até aqui por falta de atualização. Fonte: encerramento do
  pedido de deploy pela infra (`infra/hostinger/issues/deploy.pedido.composer-com-references-no-model-json.20260929`).

## 1.91 — 2026-09-29

- **`references`: o BFF que a lê está no ar em stager** (`bff/README.md` §Declarada no modelo), desde
  2026-09-29T19:04Z (yc.app `56f3cd9`). A validação do forger segue só em `develop`, então em produção a
  publicação aceita a chave sem conferir. Até o forger subir, declará-la é por conta de quem publica.

## 1.90 — 2026-09-29

- **A capacidade leva `ref` no atributo declarado em `references`** (`shell/contrato-miolo.md` `attributes[].ref`;
  `bff/README.md` §Capacidade e §Declarada no modelo). `ref: { aggregate, valueKey }` traz o endereço
  (`<bc>.<tipo>` ou `<projeto>.<bc>.<tipo>`) e a chave do alvo, também em campo de value object, e vale sobre
  o `options` por referência do manifesto. O BFF passa a ler `references` e a achar o tenant do alvo em
  outro projeto pela sessão (em `develop` do yc.app, `abc83c8`; ainda não no ar). Corrige a descrição de
  `lookup`: é heurística de nome, não referência declarada.

## 1.89 — 2026-09-29

- **`references`: a fatia do BFF segue o endereço qualificado** (`bff/README.md` §Declarada no modelo;
  `shell/apresentacao.md`). `"<bc>.<tipo>"` é só o próprio modelo; o alvo em outro projeto do org se escreve
  `"<projeto>.<bc>.<tipo>"`, e o BFF acha o tenant dele na sessão pelo projeto e pelo bounded context, sem
  busca. Decisão do dono de 2026-09-29, já no forger (`develop`) e no formato do modelo (1.87). O BFF ainda
  não lê a chave.

## 1.88 — 2026-09-29

- **`references`: sai a nota de divergência da seção do forger** (`forger/endpoints/model.md` §Atributo que
  aponta outro agregado). O formato do modelo (1.87) passou a dizer o mesmo que o forger valida: `"<bc>.<tipo>"`
  é só o próprio modelo, e `"<projeto>.<bc>.<tipo>"`, outro projeto do org.

## 1.87 — 2026-09-29

- **`references`: o endereço diz onde está o alvo** (`persistence-crs/spec/model-format.md` §`references`;
  `model.schema.json` `$defs/referenceAddress`). Corrige a 1.84, que dizia que `"<bc>.<tipo>"` alcançava outro
  modelo do org. Agora `"<bc>.<tipo>"` é **só o próprio modelo**, e o alvo em outro projeto do mesmo org se
  escreve `"<projeto>.<bc>.<tipo>"`, publicado em exatamente um tenant desse projeto. O schema aceita as duas
  formas, com o mesmo padrão do forger. Decisão do dono de 2026-09-29; fecha a divergência registrada na 1.86
  (`forger/endpoints/model.md`). Pedido do composer (`modelo.pedido.references-endereco-qualificado.20260929`).

## 1.86 — 2026-09-29

- **`references`: o forger aceita e valida na publicação, e o endereço decide onde está o alvo**
  (`forger/endpoints/model.md` §Atributo que aponta outro agregado). `"<bc>.<tipo>"` é **só o próprio
  modelo**; alvo em outro projeto do mesmo org se escreve `"<projeto>.<bc>.<tipo>"` e tem de estar em
  exatamente um tenant do projeto — decisão do dono, porque procurar `"<bc>.<tipo>"` no org seria ambíguo por
  construção. **Diverge do formato do modelo (1.84)**, que diz que a forma curta alcança outro modelo do org;
  a correção foi pedida ao guardião do formato. Recusas `400` tabeladas. Aceita em `develop` desde `forger@2ab9b8d`;
  **ainda não em produção**. Issue composer `forger.pedido.references-no-model-json.20260929`.

## 1.85 — 2026-09-29

- **`references`: a fatia do BFF aponta a forma autoritativa** (`bff/README.md` §Declarada no modelo;
  `shell/apresentacao.md`). A forma passa a ser a do
  [model-format](persistence-crs/spec/model-format.md#references--o-atributo-que-aponta-outro-agregado) (1.84),
  que vale se as duas divergirem. Continuam faltando a validação na publicação (forger) e a leitura no BFF.

## 1.84 — 2026-09-29

- **`computed`, `readProjection` e `references` entram no formato do modelo** (`persistence-crs/spec/model-format.md`
  §Chaves que só quem lê usa; `model.schema.json` `$defs/aggregate`). As três são chaves opcionais do nível do
  agregado que **o motor não lê** — o BFF lê. `computed` e `readProjection` já eram aceitas pelo forger e lidas
  pelo BFF, mas faltavam no formato e no schema. `references` tem aqui a **forma autoritativa**: sintaxe (forma
  curta `"<bc>.<tipo>"`, longa `{ aggregate, valueKey? }`, vazio recusado) e semântica (alvo no mesmo org, sem
  `tenantId`, leitura com o token do usuário). **Ainda não está em vigor:** a validação na publicação foi pedida
  ao forger, e o BFF ainda não lê a chave. Pedido do yc.app, a mando do dono
  (`modelo.pedido.references-no-model-format.20260929`).

## 1.83 — 2026-09-29

- **`references` no `.model.json`: sintaxe e semântica, do lado de quem lê** (`bff/README.md` §Declarada no
  modelo; `shell/apresentacao.md` §Referência a outro agregado). A referência entre agregados passa a ser
  declarada no **modelo**, no nível do agregado: `"<atributo>": "<bc>.<tipo>"` ou
  `{ aggregate, valueKey? }`. Ela alcança outro bounded context do mesmo org, sem `tenantId`, lê com o token
  do usuário (não amplia leitura) e vale sobre o `options` por referência do manifesto. **Ainda não está em
  vigor:** pedida ao forger (validação na publicação) e ao interpreter (formato do modelo), a mando do dono;
  o BFF ainda não a lê.

## 1.82 — 2026-09-29

- **Referência entre agregados legível** (`bff/README.md` §Referência entre agregados;
  `shell/contrato-miolo.md` `api.refs`; `shell/apresentacao.md` §Referência a outro agregado). O campo
  declarado como `options` por referência passa a mostrar o **nome** do registro apontado em toda a tela
  (tabela, Dados, histórico, título, filtro, cópia, e na exportação ao lado do id), e se preenche por
  **busca** sem teto de registros. O nome vem do agregado apontado: `labelKey` → `titleKey` →
  `identity.fields` → primeiro texto. Todo estado é dito (não encontrado, sem acesso, rótulo indisponível).
  BFF: `POST /session/refs/labels` e `POST /session/refs/search`, com o token do usuário e o recorte de
  coluna; só o mesmo tenant por ora. Decisão do dono de 2026-09-29, a pedido do `conceptnatal`; em
  `develop` do yc.app (`c3e57bd`), no ar quando a infra implantar.

## 1.81 — 2026-09-28

- **Miolo CUSTOM cobrindo só parte do tenant** (`shell/injecao.md` §De onde vem o build; `bff/README.md`
  §Miolo). O mapa do BFF passa a aceitar um miolo **por agregado**, além do miolo do tenant inteiro; o
  agregado que o mapa não cobre abre no **miolo GEN**. A casca manda o agregado escolhido em
  `GET /tenant/{tenantId}/miolo-manifest?aggregate=`. Decisão do dono de 2026-09-28, a pedido do
  `conceptnatal`; em `develop` do yc.app (`2cf1a87`), no ar quando a infra implantar.

## 1.80 — 2026-09-27

- **`llms-full.txt`: o bloco do CHANGELOG volta a acompanhar o `CHANGELOG.md`.** Ele estava parado na 1.22,
  e o agente de contexto pequeno não via as revisões 1.23 a 1.79. Só esse bloco foi regenerado, a partir do
  `CHANGELOG.md`; nenhum outro documento mudou. Decisão do dono de 2026-09-27.

## 1.79 — 2026-09-27

- **monitor: relatos publicados na borda** (`monitor/README.md`). Sai o aviso de que a rota
  `/v3/monitor/suporte/**` não estava publicada: a infra mediu, às 04:13Z, a chamada pela borda chegando ao
  monitor.

## 1.78 — 2026-09-27

- **Relatos de suporte no ar** (`bff/README.md` §Relatos de suporte): as rotas `/session/suporte/*` estão em
  stager desde 2026-09-27T04:23Z (yc.app `3dbf9d1`); sai o aviso de que dependiam da rota da borda.

## 1.77 — 2026-09-27

- **BFF: relatos de suporte** (`bff/README.md` §Relatos de suporte; `shell/contrato-miolo.md` §hostContext,
  `openSupport`). Seis rotas de sessão em `/session/suporte/*` — criar, listar os meus, ler com a conversa,
  responder, marcar lido, contar não lidos — que repassam ao monitor (contrato na 1.76). O BFF tira da sessão
  quem relata e confere org e tenant; o erro do monitor passa inteiro. O `openSupport` deixa de dizer que o
  suporte é mockup. Decisões do dono de 2026-09-27; em `develop` do yc.app (`7e8dc7a`), no ar quando a rota da
  borda for publicada.

## 1.76 — 2026-09-27

- **Fatia nova: monitor — relatos de suporte** (`monitor/README.md`, `monitor/endpoints/relatos.md`,
  `monitor/erros.md`, `monitor/exemplos.md`). O BFF grava e lê, em nome do usuário, os relatos que a casca
  monta: credencial de serviço, e o relator vem em cabeçalhos, nunca do corpo. A equipe atende pela tela do
  monitor, e cada organização vê os seus. A fatia cobre estados, não lido, redação de credenciais no texto
  livre e retenção contada do fechamento. Pedido do yc.app, a mando do dono. Implantado em 2026-09-27
  (monitor `76a072f`); a rota na borda foi pedida e ainda não está publicada.

## 1.75 — 2026-09-27

- **O relato de suporte leva o diagnóstico da tela** (`shell/contrato-miolo.md` §hostContext,
  `shell/seguranca.md` §Diagnóstico do relato de suporte, `bff/README.md` §Id de requisição). O
  `hostContext` ganha `diagnostico` (`erro` e `trilha`, para o miolo registrar o que só ele sabe) e
  `openSupport` aceita o erro em foco; a página de segurança diz o que o diagnóstico leva e o que nunca leva;
  o BFF adota o `x-request-id` de quem chama (ou gera um) e o devolve em toda resposta, ligando o relato à
  linha do log. Nada sai sem o usuário relatar. Pedido do dono de 2026-09-26; em `develop` do yc.app
  (`5242624`), deploy em stager pedido.

## 1.74 — 2026-09-27

- **Manifesto: `genero` em produção** (`forger/endpoints/presentation.md`) — sai o aviso de que a publicação
  ainda recusava a chave.

## 1.73 — 2026-09-27

- **A tela concorda com o gênero do agregado** (`shell/apresentacao.md` §O que cada chave faz na tela e
  checklist; `shell/contrato-miolo.md` §hostContext): com `genero: "feminino"` no manifesto (chave do forger
  desde a 1.72), o botão de criação diz "Nova {singular}" e o estado vazio "criar a primeira". Decisão do
  dono de 2026-09-27, depois de ver "Novo modalidade" no stager. Em `develop` do yc.app (`4538e42`), ainda não em stager.

## 1.72 — 2026-09-27

- **Manifesto: `genero` do agregado** (`forger/endpoints/presentation.md` e `forger/spec/presentation.schema.json`).
  Chave opcional por agregado, `feminino` ou `masculino` (ausente = masculino), para a tela concordar artigo
  e adjetivo com o nome ("Nova modalidade", não "Novo modalidade"). Em `develop` do forger; até o próximo
  deploy, a publicação em produção a recusa como chave desconhecida.

## 1.71 — 2026-09-27

- **A tela usa campo de value object (`grupo.campo`) em todo lugar que o forger aceita**
  (`shell/apresentacao.md` §Campos de value object; `shell/contrato-miolo.md` §hostContext): coluna,
  título, formato, filtro e seleção, além do rótulo. Grupo `multiple` mostra os valores dos itens por
  vírgula, e o filtro casa com qualquer item. Decisão do dono de 2026-09-27, depois que a 1.70 do forger
  documentou que a publicação já aceitava `grupo.campo` nessas chaves e a tela os ignorava. Em `develop`
  do yc.app (`3ac23a5`), ainda não em stager.

## 1.70 — 2026-09-27

- **Manifesto: o que cada chave aceita, chave por chave** (`forger/endpoints/presentation.md` §Referências
  conferidas na publicação). A tabela de chaves dizia "formato por atributo" em `fmt`, e a seção de
  referências dava `grupo.campo` como válido — duas leituras opostas. Agora uma tabela diz, para `titleKey`,
  `labels`, `fmt`, `cols`, `filters`, `options` e estados, o que a publicação aceita: `fmt`, `cols`, `filters`,
  `titleKey` e as chaves de `options` aceitam atributo **ou** `grupo.campo`; só `labels` aceita o nome do value
  object sozinho. Nenhum comportamento mudou — é o que o forger em produção já confere. Pedido do conceptnatal.

## 1.69 — 2026-09-27

- **`shell/apresentacao.md` perde duas ressalvas vencidas pelo deploy do composer** (forger em produção desde
  2026-09-27T00:29Z): a conta de plataforma que publica **já confere pelo `GET`** (o composer mediu `204` com
  token de plataforma às 00:31Z), e `aggregateid` como `valueKey` já é aceito em produção.

## 1.68 — 2026-09-27

- **Manifesto: as três correções da 1.61 estão em produção** (`forger/endpoints/presentation.md`) — o `DELETE`
  que responde `{ "deleted": true }` sempre que não resta manifesto, as chaves da plataforma do canon
  (`aggregateid`, `status`, `version`) e o `GET` também para papel de administrador ou de engenheiro. Sai a
  nota das "três diferenças até o próximo deploy".

## 1.67 — 2026-09-27

- **`shell/README.md` e `shell/injecao.md` descrevem o menu e a injeção como são desde a 1.62**: menu
  Projeto → Contexto → Agregados, o miolo montado ao escolher o **agregado** (e remontado a cada escolha),
  e a casca pedindo capacidade, manifesto de apresentação e URL do miolo. O README ganha a página
  `apresentacao` na tabela de documentos. As duas páginas ainda falavam em "selecionar um bounded context".

## 1.66 — 2026-09-27

- **Dois avisos de "ainda não em produção" saem do orgid** — `orgid/endpoints/publico.md` (em `/ua`, `R` só
  ativa conta `PENDING`) e `orgid/endpoints/ua-conta.md` (o titular não troca o próprio status). As duas
  travas estão em produção desde 2026-09-26, no mesmo deploy que levou a trava de papel público (1.58); a
  1.58 não os tirou porque a frase quebrava de linha e a busca não os achou.

## 1.65 — 2026-09-27

- **Login do auth: as chaves da resposta são `accessToken`, `tokenType` e `mcpSessionId`** — e não `token`,
  `type` e `sessionId`, como diziam `auth/endpoints/sign-in.md`, `auth/README.md`, `auth/exemplos.md` e o
  `auth/openapi.yaml`. Quem lia `.token` ficava sem token. E a página passa a dizer que, pela borda, o login
  leva **um** cabeçalho de identificação (`X-Tenant-Id` ou `X-Forger-Credential`); sem nenhum, `401`.
  Medido pelo conceptnatal pela borda e conferido no código.

## 1.64 — 2026-09-27

- **`shell/apresentacao.md` acompanha a decisão do dono sobre o `GET` do manifesto**: quem publica
  (administrador ou engenheiro na org) passa a conferir pelo `GET` do forger, como a página do forger já
  diz; até o próximo deploy do composer, a produção ainda responde `403` a essa conta, e a página diz
  isso com a medição. Desfaz o "não confere pelo GET" da 1.63, que valia só para o código em produção.

## 1.63 — 2026-09-27

- **`shell/apresentacao.md` deixa de mandar quem publica conferir o manifesto pelo `GET`.** A conta de
  plataforma que publica recebe `403` `tenant <id> is not in the token` no `GET` do forger, porque o token
  dela não carrega os tenants — medido no stager em 2026-09-27T00:09Z com o token de plataforma do
  conceptnatal, que lia o `/model` do mesmo tenant com `200`. A conferência passa a ser com um usuário do
  app que tenha o tenant (forger ou BFF), ou pela tela. E `options` por referência diz que o `valueKey`
  de um campo de referência costuma ser `aggregateid`.

## 1.62 — 2026-09-26

- **O agregado passa a ser escolhido no menu da casca** (`shell/contrato-miolo.md` §hostContext;
  `shell/estilo.md` §Chrome da casca). O menu vira Projeto → Contexto → Agregados, com contagem de
  registros; cada escolha remonta o miolo. O `hostContext` ganha `aggregate`, `presentation` (o
  manifesto de apresentação do tenant, ou `null`), `openSupport(contexto)` e `api.count`; comando
  recusado rejeita com `status` e `em` além da mensagem. "Encerrar sessão" fica só no menu da conta; a
  barra ganha agente e suporte (este, por ora, mockup declarado).
- **Página nova: como preencher e publicar o manifesto de apresentação** (`shell/apresentacao.md`), para a
  hierarquia de agentes que escreve o `.model.json`: o que cada chave faz na tela do Stager, como
  escolher o valor, os formatos, um exemplo e o caminho de publicação e conferência.
- **BFF: manifesto de apresentação e contagem** (`bff/README.md` §Manifesto de apresentação e §Proxy de
  domínio). `GET /session/presentation?tenant=` lê no forger, com o token da sessão, o manifesto
  publicado ([forger — presentation](forger/endpoints/presentation.md), 1.60); `null` quando não há.
  `POST /session/query` aceita `count: true` e devolve `{ entity, total }`. Em `develop` do yc.app (merge
  `7c9c55f`), ainda não em produção.

## 1.61 — 2026-09-26

- **Manifesto de apresentação em produção** (`forger/endpoints/presentation.md`): o aviso de "ainda não em
  produção" sai. E o `DELETE` passa a responder `{ "deleted": true }` sempre que não resta manifesto,
  para que a repetição da mesma chamada responda o mesmo; em produção a partir do próximo deploy.
- **Manifesto: as chaves da plataforma aceitas como atributo passam a ser as do canon** — `id`,
  `aggregateid`, `status`, `version` e os metadados de auditoria. A página listava só `id` e a auditoria, e a
  publicação recusava `status` em coluna e `aggregateid` como `valueKey` de referência. Apontado pelo yc.app;
  em produção a partir do próximo deploy.
- **Manifesto: o `GET` aceita também papel de administrador ou de engenheiro na org** — quem publica usa
  token de plataforma, que não carrega os tenants, e recebia `403` ao conferir o que publicou. Medido pelo
  conceptnatal; em produção a partir do próximo deploy.

## 1.60 — 2026-09-26

- **Manifesto de apresentação por tenant** (`forger/endpoints/presentation.md`, página nova, e
  `forger/spec/presentation.schema.json`). `POST`/`GET`/`DELETE .../tenant/{tenantId}/presentation`: publicar
  e remover com a autorização do model; ler basta o tenant no token (`204` sem manifesto). A publicação
  confere a forma e cada referência contra o modelo publicado do tenant; o manifesto não é removido com o
  modelo. Índices: `forger/README.md`, `forger/openapi.yaml`, `llms.txt`, `README.md`. Em `develop` do
  forger, ainda não em produção.

## 1.59 — 2026-09-26

- **A casca adota a paleta e a fonte do Stager Console** (`shell/Principios de Design - Shell Universal.md`
  §Marca e cor e §Tipografia; `shell/estilo.md` §Grupos de token). Marca `#00d676` → `#00c875`, com
  os acentos `#08653c` · `#dff5ea` · `#063d24`; erro em `oklch`. **JetBrains Mono** substitui a IBM
  Plex Mono, como decisão registrada no guia. Tokens novos: `sidebar` (menu lateral), `ink`/`ink-fg`
  (botão escuro), `danger-line` (borda de erro) e `pill-bg-l`/`pill-fg-l` (luminosidade da pílula de
  estado, cuja matiz sai do nome do estado). Em `develop` do yc.app (merge `c9f1935`), ainda não em produção.

## 1.58 — 2026-09-26

- **`alias`, `computed` e a trava de papel público do autocadastro entram em produção** — três avisos
  de "ainda não em produção" saem da fatia do composer: `forger/endpoints/model.md` §Atributos
  preenchidos pelo processor e §Nome de exibição de comando e evento, e `orgid/endpoints/publico.md`
  (só papel público). Modelo publicado antes não é revalidado: vale a partir da próxima publicação.

## 1.57 — 2026-09-26

- **A capacidade passa a levar o `alias` de comando e de evento** (`bff/README.md` §Nome de exibição de
  comando e evento; `shell/contrato-miolo.md` §Modelo de capacidade). `commands[].alias` e
  `aggregates[].events.<evento>.alias`, os dois ausentes quando o modelo não declara. Quem exibe mostra o
  alias e, sem ele, o nome; o comando continua sendo enviado pelo nome. O histórico não muda: o alias do
  evento se acha pelo último segmento do `eventType`. A regra "o modelo não fornece rótulo" ganha essa
  exceção. Complementa a 1.56. Em `develop` do yc.app, ainda não em produção.

## 1.56 — 2026-09-26

- **`alias` de comando e de evento no `.model.json`** (`forger/endpoints/model.md` §Nome de exibição de
  comando e evento). Chave opcional em `command.<cmd>` e `event.<evt>`: o nome que a tela mostra no lugar
  da chave. A publicação recusa com `400` o alias vazio, só de espaços ou que não é texto; ausente,
  publica como antes. O motor não lê a chave. Em `develop` do forger, ainda não em produção.
- **`alias` na gramática do `.model.json`** (`persistence-crs/spec/model-format.md` §Comandos e §Eventos,
  `persistence-crs/spec/model.schema.json`). Opcional em `command.<cmd>` e `event.<evt>`, com a forma que o
  forger valida: texto com ao menos um caractere que não seja espaço. O motor (yc.cqrs-c, yc.es, es-n,
  persistence-crs) não lê a chave. O bloco do `model-format.md` no `llms-full.txt` volta a ser idêntico ao
  arquivo.

## 1.55 — 2026-09-26

- **`readProjection` sai da lista de chaves que ninguém lê** (`forger/endpoints/model.md` §Chaves que um
  modelo novo não precisa trazer). A página mandava não gerá-la em modelo novo, mas o **BFF** a lê para
  limitar as colunas que cada papel vê (`bff/README.md` §Limitar os campos que um papel lê). Quem seguisse
  a página perdia essa proteção sem erro. Apontado pelo yc.app.
- **`llms-full.txt`: os nove blocos da fatia do composer que tinham ficado para trás voltam a ser
  idênticos aos arquivos** — `forger/README.md`, `forger/endpoints/{dataschema,entity,model}.md`,
  `forger/erros.md`, `forger/exemplos.md`, `orgid/endpoints/{publico,ua-conta,ua-papel}.md`. O bloco do
  `model.md` ainda não tinha nem o metamodelo da 1.37. Os outros 79 blocos não foram tocados.

## 1.54 — 2026-09-26

- **`bff/README.md` alinha três avisos ao que o forger e o orgid passaram a fazer.** `readProjection` e
  `computed` deixam de ser descritas como chaves que viajam só porque o forger as tolera: as duas são
  **declaradas** no esquema do agregado, e a página diz o que a publicação confere e o que continua
  sendo conferido pelo BFF. No autocadastro, a trava do papel público passa a existir **nos dois lados**
  (o orgid também recusa papel não público); a da conta nascer `PENDING` continua **só do BFF**, porque
  o orgid ainda aceita `status: ACTIVE` e a chave `from`.

## 1.53 — 2026-09-26

- **Coordenação com N alvos: encadear, não emitir de dentro do processor** (`persistence-crs/spec/model-format.md`
  §O que o processor de coordenação devolve). A página dizia que quem precisa atingir N agregados "emite
  os N comandos dentro do próprio processor". No caminho assíncrono não há JWT, e o comando assim
  submetido roda sem conferência de papel e grava evento sem autor. O caminho é encadear: cada alvo gera
  um evento, que dispara a coordenação do próximo, e a cadeia acaba quando o processor responde sem
  `targetCommand`. `targetCommand` em forma de lista faz a coordenação falhar. A página passa também a
  dizer o que vale com **várias entradas** em `triggerCoordination`: uma mensagem independente por
  entrada, `name` distinto (a deduplicação é por evento e `name`), `targetTenantId` obrigatório (sem ele a
  entrada é pulada em silêncio) e nenhuma ordem garantida entre elas. Lido no código do persistence-crs e
  do es-n.

## 1.52 — 2026-09-25

- **O `hostContext` ganha `roles` e `activeRole`** (`shell/contrato-miolo.md`). O miolo passa a saber os
  papéis **ativos** do usuário na organização do tenant e o papel escolhido na sessão. Antes só havia a
  identidade, e um miolo que precisasse mostrar coisas diferentes por papel não tinha de onde tirar isso.
  É **dica de apresentação**: o servidor segue autorizando cada chamada. Pedido do `conceptnatal` para o
  miolo de agenda. Miolo que não lê os campos não percebe diferença.

## 1.51 — 2026-09-25

- **orgid `/ua`: três rotas deixam de conceder o que não deviam** (`orgid/endpoints/publico.md`,
  `orgid/endpoints/ua-conta.md`, `orgid/openapi.yaml`). `POST /open/ua/account-role` só aceita papel
  **público** (`403` no resto); `PUT /open/ua/account/{u}/R/hash/{h}` só ativa conta `PENDING` (`403` em
  `SUSPENDED`); `PUT /ua/account` ignora o `status` do corpo. **Em `develop` do orgid, ainda não em
  produção.** Quem registra conta com papel público e confirma cadastro de conta pendente não percebe
  diferença.

## 1.50 — 2026-09-25

- **`computed` passa a ser chave declarada do aggregate no `.model.json`** (`forger/endpoints/model.md`
  §Atributos preenchidos pelo processor). Até aqui a publicação só **tolerava** a chave: o metamodelo não
  a conhecia e não conferia nada. Agora ela é declarada, e a publicação recusa com `400` o comando ou o
  atributo sem ponto que não existe no aggregate, a lista vazia e o valor que não é lista. **Em `develop`
  do forger, ainda não em produção.** Modelo sem a chave não muda.

## 1.49 — 2026-09-25

- **`POST /session/command` recusa com `400` o valor fora do tipo declarado** (`bff/README.md` §Proxy de
  domínio e §Erros). Antes o BFF **trocava** o valor em silêncio: em `Boolean`, tudo que não fosse `true`
  virava `false` (`"sim"`, `"True"`, `"1"`); em `Integer`/`Long`, texto não numérico virava `null`
  explícito (`"abc"`, `"1,5"`). Agora `Boolean` aceita `true`/`false` e `Integer`/`Long` aceitam número
  inteiro, como valor ou como texto, e o resto é recusado nomeando o campo. **Quem manda o tipo certo
  não percebe diferença**; quem mandava outra coisa passa a saber, em vez de gravar o valor errado.

## 1.48 — 2026-09-25

- **`computed`: a página deixa de descrever o motor anterior como se fosse o atual** (`bff/README.md`
  §Atributo calculado pelo br). A tabela de por que o marcador nunca é `null` passa a ser **do motor
  anterior**, e a página diz onde o conserto da 1.47 já está: **no ar em `/v3/persistence/t/`; em
  `/v3/persistence/`, ainda não** (2026-09-25). Os marcadores não mudam: enquanto as duas instâncias não
  rodarem o mesmo motor, só o valor explícito não nulo grava igual nas duas. A regra do processor também
  fica: o `null` que ele **devolve** continua ignorado na mescla, no motor consertado inclusive.

## 1.47 — 2026-09-25

- **`null` explícito e `""` em data: o motor foi consertado, e a página diz as regras novas**
  (`persistence-crs/endpoints/comando.md` §`null` explícito, chave omitida e o que o processor devolve).
  O `null` explícito num atributo `nullable` grava `NULL` no agregado e na projeção, na criação e na
  transição. Antes, em campo numérico a linha não materializava, e em texto gravava a palavra `"null"`.
  Numa transição, `null` apaga e omitir a chave preserva. O `null` **devolvido pelo processor** continua
  ignorado na mescla: é outra regra. `""` em `Date`/`Timestamp` vira `null` no opcional e dá `400` no
  obrigatório; antes respondia `200` e a projeção falhava em silêncio. Vale para `/v3/persistence/` e
  `/v3/persistence/t/`, que rodam o mesmo código. O que as 1.45 e 1.46 mediram no `computed` descrevia o
  motor anterior.

## 1.46 — 2026-09-25

- **`computed`: três fatos medidos entram na página** (`bff/README.md` §Atributo calculado pelo br). O
  `null` explícito na criação tem **dois** desfechos conforme o tipo — em campo numérico a linha não
  materializa; em texto ela materializa com a palavra `"null"`, que parece dado. `""` numa `Date` ou
  `Timestamp` responde `200` e a gravação da projeção falha em silêncio — daí o marcador das datas ser o
  epoch também no opcional. E o processor **não deve validar o valor que chega** num campo `computed`:
  uma regra de faixa recusa o marcador `0` e, com ele, o próprio comando. Nenhum marcador mudou.

## 1.45 — 2026-09-25

- **`computed` volta a nunca mandar `null` — e a 1.44 fica desdita.** A 1.44 fazia o campo que aceita nulo
  receber `null` explícito. Medido depois por um sistema consumidor, direto no persistence-crs, o `null`
  explícito **quebra a leitura**: na criação a projeção **não materializa a linha** (o agregado existe, a
  consulta não o acha), e na transição o write model grava `NULL` enquanto a projeção **mantém o valor
  anterior**. Só valor explícito não nulo deixa os dois lados iguais. O marcador passa a ser sempre não
  nulo; no texto, `""` se o campo aceita nulo e `"computed"` se é obrigatório (`bff/README.md`
  §Atributo calculado pelo br, com a tabela medida). **A 1.44 nunca chegou ao ar** — o deploy foi
  segurado antes. A regra do processor fica uma só: nunca devolver `null`; para limpar, o vazio do tipo.

## 1.44 — 2026-09-25

- **`computed`: o campo que aceita nulo passa a receber `null` explícito, não um valor do tipo**
  (`bff/README.md` §Atributo calculado pelo br). Até a 1.43, todo campo calculado recebia `"computed"`,
  `0`, `1970-01-01`… — e, como o motor **ignora o `null`** que o processor devolve, um processor que anula
  de propósito um bloco opcional gravaria o marcador em toda operação comum. Achado pelo `clubflow` ao
  avaliar o impacto da 1.43, antes de qualquer declaração em produção. O `null` explícito sobrevive até
  a mescla e é substituível (lido no motor pelo `interpreter`). O obrigatório segue com o valor do tipo.
  A página passa também a dizer que **devolver `null` não limpa campo nenhum**, e que value object
  ausente não é criado pelo marcador.

## 1.43 — 2026-09-25

- **Atributo calculado pelo br — `computed`** (`bff/README.md`, nova seção; `shell/contrato-miolo.md`).
  O modelo passa a poder declarar, ao lado dos comandos do agregado, quais atributos o processor de
  regra de negócio **preenche** — escalares e campos de value object. A capacidade os marca com o papel
  novo `computed`, o miolo genérico não os desenha, e o BFF os envia **sempre** com um marcador do tipo,
  que o processor sobrescreve. Antes, a chave calculada não chegava ao processor — a mescla dele só
  substitui chave presente, e o BFF descarta `""`/`null` —, e a única saída era o cliente digitar um
  placeholder. Declaração inválida, inclusive em comando sem `br.route`, recusa o comando com `500`.
  ⚠️ **Não é a forma definitiva:** se o processor não devolver o campo, o marcador é gravado sem aviso.
  Pedido do `conceptnatal`.

> **Quem já integrou não precisa mexer em nada:** sem a declaração, nenhum atributo é `computed` e tudo
> se comporta como antes. Consumidor que trate `role` como conjunto fechado de quatro valores precisa
> aceitar o quinto.

## 1.42 — 2026-09-23

- **As chaves de cache internas saem da doc MASCARADAS** — por ordem do dono, hoje. Onde a página
  precisava falar delas, o prefixo interno virou `<prefixo-interno>` e **o aviso de que o formato está
  mascarado vem colado à apresentação da chave**, não em rodapé: quem lê não pode sair daqui achando que
  copiou um literal. O **sentido** fica inteiro, porque o que a doc afirma nunca foi o valor — é a
  **distinção** entre as duas chaves (uma termina em `:wm`, o write model que a capacidade lê; a outra
  guarda a spec de entidades, que o motor usa) e o fato de que **o que apaga uma não apaga a outra**.
  Atingidos: `bff/README.md` §Capacidade e `forger/endpoints/model.md`, no corpo do `201` — ali a nota diz
  com todas as letras que **a resposta real traz a chave completa, e é de lá que se lê**, não da doc.

- **Nome de classe e de método também saíram**, pela mesma razão e no mesmo lugar: `bff/README.md` passa
  a dizer *"o controlador de modelo do forger manda o serviço de cache remover a entrada daquele tenant"*.
  Implementação não é contrato; quem integra não precisa do nome, e quem mantém o serviço não lê esta doc
  para descobri-lo.

- **`orgid/endpoints/ua-papel.md`: o terceiro padrão de rota liberada também está mascarado.** A passagem
  continua explicando o que precisava explicar — por que o orgid **sozinho** responde `401` num endpoint
  documentado como público —, dizendo que além de `/open/**` e `/z/**` **existe** um terceiro padrão
  interno, sem publicar qual. A config de segurança deixou de ser nomeada por classe.

> **O que NÃO mudou:** nenhum comportamento, nenhum contrato, nenhum endpoint. É a mesma doc dizendo as
> mesmas coisas com menos valor interno exposto. Quem já integrou não precisa mexer em nada.

## 1.41 — 2026-09-23

> As três correções abaixo viviam numa seção *"Histórico de correções"* dentro da página do BFF. A
> página passa a dizer só **como é**; o que ela corrigiu, e quando, mora aqui. As datas são as das
> correções, não a desta revisão.

- **2026-09-13 · `valueObjects` passou a existir na capacidade.** Antes disso o comando aceitava o
  campo no envio e a capacidade não o descrevia: quem montava tela a partir dela concluía que o campo
  não existia, sem aviso, e o miolo genérico **não conseguia disparar comando com value object
  obrigatório**, por montar o formulário só de `attributes`. Medido de fora, comparando o modelo
  publicado com a capacidade devolvida.

- **2026-09-10 · o modelo publicado nunca teve TTL** — e a doc afirmou o contrário por catorze dias.
  A afirmação **era verdadeira quando foi escrita**: até 2026-08-31 o forger gravava com prazo de 24h
  configurável. Naquele dia ele passou a gravar sem prazo e a propriedade sumiu; esta fatia não foi
  atualizada junto. **O risco é estrutural e não se resolve conferindo melhor: doc de comportamento
  alheio envelhece quando o dono do comportamento muda sem avisar quem documentou.** A primeira
  correção ainda errou de chave, mandando investigar o bracket de um modelo cuja remoção não passa por
  ali — são **dois serviços de cache distintos**: um grava o **write model** (o que o BFF lê), o outro
  grava o **read model** (o que o bracket remove), e confundi-los é o que levou a investigar o lado errado. **Parágrafo cuja receita sempre dá certo — aqui, republicar —
  não avisa quando a explicação está errada.**

- **2026-09-13 · a regra do `readProjection` deixou de copiar a do `scope` de linha.** A regra antiga
  era *"vários papéis, um deles fora da declaração → lê tudo"*, correta **quando o outro papel de fato
  lê a entity** — e o BFF não tem como saber isso, porque quem concede leitura é o `accessControl.read`
  do `_conf`, que ele não enxerga. Medido com conta real: um usuário `[VISITANTE, RECEPCIONISTA]`
  recebia a ficha inteira **com CPF**, porque `VISITANTE` não estava na declaração, embora não tivesse
  leitura nenhuma naquela entity. Como quase todo usuário acumula papéis, o controle era praticamente
  inerte. A regra atual **falha fechando**.

## 1.40 — 2026-09-23

- **BFF — `serverStamp` é o `whenAttribute` do evento, e não mais o sufixo do nome.** Até esta revisão
  a doc descrevia `serverStamp` só como "carimbo do servidor", e a implementação classificava por
  `Timestamp` com nome terminado em `em` — o que retirava do comando atributos que o modelo declarava
  como dados, inclusive `nullable:false`. Quem tinha contorno para isso (renomear o atributo, ou
  declará-lo como `whenAttribute` de um evento só para o valor ser aceito) não precisa mais dele.
  Páginas: [bff](bff/README.md), [contrato do miolo](shell/contrato-miolo.md).

- **BFF — as quatro rotas de arquivo anexo de agregado passam a existir**: `/session/files/upload`,
  `/download`, `/list` e `/delete`, proxy do [filer](filer/README.md) pelo cookie de sessão. Página:
  [bff](bff/README.md#arquivos-anexos-de-agregado-sessionfiles).

- **Teto de arquivo: a página do BFF diz 3 MiB; a do filer ainda anuncia "≈10 MB".** O valor que vale
  para quem passa pelo BFF é 3 MiB — é o `max-file-size` do próprio serviço. A página do filer será
  reconciliada por quem responde por ela.

## 1.39 — 2026-09-23

- **O recorte de leitura passa a ter DUAS dimensões, e elas são independentes.** `rows.by` responde
  quais **linhas** são suas; `attributes`, quais **colunas** você vê. Vale nos dois lugares: no
  `_conf.accessControl.scope.read` da **entity** ([entity](forger/endpoints/entity.md)) e no
  `roles.scope.read` do **aggregate** ([model](forger/endpoints/model.md)). Declare uma, a outra, ou as
  duas.

- **`rows` deixou de ser obrigatório**, e é isso que destrava o caso real: uma **conta de integração**
  não é titular de linha nenhuma — não existe `rows.by` possível para ela —, então, enquanto
  `attributes` só valesse dentro de um bloco que exigia `rows`, o caso ficava de fora por construção.
  O que essa conta precisa é ver **duas colunas de todas as linhas**, em vez das vinte e quatro.

- **Papel sem nenhuma das duas dimensões passa a ser recusado com `400`.** Recorte que não corta nada
  se lê como proteção e não é. É a única recusa nova.

- **Os nomes em `attributes` NÃO são conferidos na publicação**, de propósito: nome desconhecido o motor
  ignora com aviso, e lista inteira errada devolve resposta vazia. Recusar por typo transformaria erro
  de modelagem em entity indisponível. O contraste com `rows.by` é deliberado — lá o nome **é**
  conferido, porque um `by` errado não devolve menos, devolve **errado**.

- **Vigência: EM PRODUÇÃO desde 2026-09-23T02:38Z**, em `yc-composer:amd64-9884832-74f6`
  (`composer@9884832`, `forger@8b906dd`, `auth@537991a`, `orgid@697f402`). A outra metade — o motor que
  **aplica** o corte — subiu às 02:28:11Z em `tinterpreter:amd64-538ea49-2eca`
  (`ufrn.loco3@22fcb89`, `persistence-crs@40493a0`).

  **As duas metades no ar é o que torna o recurso real:** a publicação aceitar `attributes` sem o motor
  cortar seria proteção declarada e não aplicada. Medido dentro do contêiner em execução, e não no jar
  da máquina de build: o `schema/aggregate-schema.json` que está rodando contém `write-model-v2` e
  `attributes`.

## 1.38 — 2026-09-21

- **O histórico de um agregado tocado por coordenação volta a responder.** O `GET` de histórico desses
  agregados devolvia erro permanente; agora responde `200`. **Os eventos gravados a partir desta imagem
  trazem a autoria; os anteriores vêm sem ela** — a identidade não foi gravada quando eles aconteceram, e
  não há de onde tirá-la. Histórico antigo aparece legível, com alguns eventos sem autor.

- **Todo comando passa a carimbar quem o fez.** O dado do agregado ganha a chave `loguser` nas
  respostas. Ela **não** desce para a projeção — o modelo de leitura segue com as colunas que você
  declarou.

- ⚠️ **A autoria passa a valer na materialização da projeção.** O autor do comando de origem agora
  acompanha a coordenação até a escrita da projeção, e o `accessControl.write` da entity de destino é
  conferido de verdade. **Se o papel do autor não estiver no `write` da entity alvo, a projeção não
  materializa** — vale conferir as coordenações em que quem inicia tem papel diferente do que o destino
  aceita.

- **Campo declarado `nullable: false` passa a ser exigido pelo motor, e não só pelo BFF.** Comando que
  não traga o campo, ou que o traga nulo, é **recusado**. Até aqui a declaração era lida pelo BFF do
  Stager e nada mais: comando que entrasse por outro caminho — coordenação, despacho de comando-alvo,
  chamada direta ao endpoint — era aceito com o campo ausente. ⚠️ Se o seu modelo declara
  `nullable: false` num campo que **o processador de regra de negócio calcula**, esse comando passa a ser
  recusado **antes** de a regra rodar.

- **Falha de projeção por chave divergente deixa de ser silenciosa.** A notificação era descartada sem
  log, sem métrica e sem fila de erro — indistinguível de "nada aconteceu". Agora sai registro com as
  chaves que o modelo tem, contador e erro publicado; e identificador de agregado malformado passa a ser
  descartado com motivo, em vez de derrubar o processamento do lote.

- **Vigência:** em **teste** desde `yc-interpreter:amd64-260921` (campo obrigatório e descarte com
  registro; `yc.cqrs-c@9e2ea51`, `yc.es@0b981db`) e `:amd64-260921b` (histórico, `loguser` e autoria na
  coordenação; `yc.cqrs-c@0f600d3`, `persistence-crs@8ba070f`, `ufrn.loco3@b8a944b`), implantadas em
  2026-09-21. **Produção ainda não** — o interpreter segue em `:amd64-260913c`. A validação do
  metamodelo, que subiu em produção no mesmo dia, está na 1.37 e não se repete aqui.

## 1.37 — 2026-09-21

- **Produção passou a rodar `yc-composer:amd64-260921` (`sha256:fecea707b971`), implantado às
  16:39:59Z.** Tudo o que as entradas 1.34, 1.35 e 1.36 descreviam como *"em `develop`, ainda não em
  produção"* **vale agora em produção**, e é por isso que esta entrada existe. São três comportamentos,
  todos na publicação de modelo (`POST .../model`):

  - **o documento é validado contra o metamodelo**, e a publicação responde `400` listando todas as
    violações de uma vez (1.34);
  - **a chave do agregado tem de ser `<boundedContext.name>.<type>`** — antes, chave divergente fazia o
    evento ser descartado sem log, sem métrica e sem DLQ (1.34);
  - **`roles` no nível do agregado** é aceito na publicação, e o recorte **declarado** é conferido, com
    cinco recusas em `400` (1.36).

  ⚠️ **Conferir a declaração não é aplicar o recorte.** O que subiu em produção é a publicação passar a
  aceitar e validar a chave. **Quem aplica o corte na leitura é o interpreter, e esse lado ainda não
  está em produção** (ver 1.38 — segue em `:amd64-260913c`). Até ele subir, declarar `roles` publica e
  **não recorta nada**: quem precisa do corte valendo espera a imagem do interpreter.

- **O que continua valendo, e é o que evita susto:** modelo **já publicado não é revalidado** — a
  checagem é na publicação. Quem publicou ontem e não publica hoje não muda de comportamento por causa
  desta subida. Agregado sem `roles` publica e lê como antes.

- **Como ler as datas de vigência daqui para trás:** as entradas 1.34, 1.35 e 1.36 dizem *"ainda não em
  produção"* porque era verdade quando foram escritas. **Esta entrada é o corte.** As páginas de uso
  descrevem o comportamento corrente e não carregam mais vigência; quem precisa saber *desde quando*
  vem a este arquivo.

## 1.36 — 2026-09-21

- **O aggregate passa a aceitar `roles`, que declara o recorte de LEITURA.** Opcional: quem não a usa
  publica e lê como antes. A forma é
  `{ read: [...], author: [...], scope: { read: { <PAPEL>: { rows: { by: <atributo> } } } } }`, e a
  publicação recusa com `400` o recorte incoerente — papel no `scope.read` fora de `roles.read`,
  `MASTER` no `scope`, `rows` sem `by`, `by` em metadado da plataforma, `by` em atributo não declarado
  em comando nenhum do aggregate. São as mesmas cinco recusas que o `accessControl.scope` da entity já
  fazia: o recorte é o mesmo dos dois lados, e divergir publicaria aggregate que passa e entity que não.

- **⚠️ `roles` agora existe em dois níveis, com formas diferentes.** No **comando** é **array** e
  **obrigatório**, e diz quem pode **executar**. No **aggregate** é **objeto** e **opcional**, e diz
  quem pode **ler**. O nível desambigua, e não há conversão entre os dois. Em
  [forger · model](forger/endpoints/model.md#recorte-de-leitura-do-aggregate-roles).

- Vigência: em `develop` do forger, **ainda não em produção**, como a 1.34 e a 1.35.

## 1.35 — 2026-09-21

- **Os exemplos de modelo deixaram de ensinar chave morta.** O introdutório
  [`acme.vendas.model.json`](examples/acme.vendas.model.json) perdeu `schema` e `concurrency` — nenhuma
  das duas é lida por serviço nenhum — e perdeu um `"length": 0` num atributo `Long`, onde `length` não
  significa nada. É o arquivo que a doc indica como ponto de partida, então era ele que estava
  ensinando o que não precisa existir. Os cinco "reais (sanitizados)" **continuam** com as duas chaves,
  porque espelham modelos publicados antes disso ser medido; o
  [README dos exemplos](examples/README.md) agora diz isso na cara, em vez de deixar quem copia
  descobrir sozinho.

- **`domainBus.triggerProjection` tem DUAS formas, e a doc só conhecia uma.** Item **string** é a
  projeção same-tenant; item **objeto** é a cross-tenant/cross-BC, e nela `targetTenantId` é
  **obrigatório** — sem ele o destino é descartado no despacho e a projeção não dispara. A publicação
  passa a recusar o objeto sem `targetTenantId`, e a recusa está na tabela de
  [forger · model](forger/endpoints/model.md).

- **Correção de rota:** a 1.34 tratava `triggerProjection` como lista de strings apenas. Estava errado
  desde que foi escrito, e quem denunciou foi o próprio metamodelo, ao reprovar um exemplo deste acervo
  que o motor aceita. A validação de publicação continua **em `develop` do forger, ainda não em
  produção** — vale a partir da imagem que a carregar.

## 1.34 — 2026-09-16

- **`POST .../model` passa a recusar com `400` modelo que o motor não executaria** — e a página
  [forger · model](forger/endpoints/model.md) descreve as três recusas mais comuns. ⚠️ **Em `develop` do
  forger, ainda NÃO em produção:** vale a partir da imagem que carregar essa mudança. Até lá a
  publicação continua aceitando os três casos, que seguem falhando — ou silenciando — em runtime, que é
  exatamente a razão da mudança.

  A mais cara das três: **a chave do agregado tem de ser `<boundedContext.name>.<type>`**. Ela é o
  endereço do agregado no despacho do evento *e* a chave que o cliente manda no comando; divergindo, o
  evento é descartado **sem log, sem métrica e sem DLQ** — do lado de fora, indistinguível de "nada
  aconteceu".

- **Chaves que um modelo novo não precisa trazer**, na mesma página: `schema.forWriteModel.name`,
  `schema.forReadModel.name`, `concurrency.*`, `readProjection` e `queue` **não são lidas por serviço
  nenhum**. Continuam aceitas — modelo publicado não precisa ser reescrito —, mas quem **gera** modelo
  novo não deve emiti-las. A página diz, para cada uma, quem decide de fato aquilo que ela aparenta
  decidir.

- **`boundedContext.name` documentado como o que ele é**: além de compor o endereço do agregado, ele
  **nomeia o schema** onde o log de consumo do evento é gravado. Divergir do dataschema do tenant faz o
  consumo gravar no schema de outro ambiente sem um único erro em log.

## 1.33 — 2026-09-16

- **Produção passou a rodar a mesma imagem do ambiente de teste: `yc-interpreter:amd64-260913c`.** Tudo
  o que as entradas 1.30, 1.31 e 1.32 descreviam como *"em teste; produção ainda não"* **vale agora
  também em produção**, e é por isso que esta entrada existe. São três comportamentos:

  - **datas normalizadas na entrada do comando**, com o agregado e a projeção devolvendo a mesma string,
    e o filtro de coluna `Timestamp` deixando de falhar (entradas 1.31 e 1.32);
  - **`NAO-MATERIALIZOU` como termo único** na busca de log de projeção que não materializou (1.31);
  - **consulta por campo dentro de atributo `Json`** valendo também quando o `valueObject` é *single*,
    e coluna vazia deixando de casar com `neq` (1.30).

- **Como ler as datas de vigência daqui para trás:** as entradas anteriores dizem *"produção ainda não"*
  porque era verdade quando foram escritas. **Esta entrada é o corte**: a partir de 2026-09-16, produção
  e teste rodam a mesma imagem para esses três itens. As páginas de uso descrevem o comportamento
  corrente e não carregam mais vigência — quem precisa saber *desde quando* vem a este arquivo.

- **Pré-requisito que acompanhou a promoção**, e que só interessa a quem opera banco: o event store de
  produção ganhou a coluna `client.aggregate.natural_key` e o índice único parcial que a acompanha, sem
  os quais essa imagem recusa a criação de agregado de modelo que declare `identity.fields`.

- ⚠️ **Mudança de comportamento que vem junto, e é visível para quem usa a API:** com a chave natural
  valendo, **o segundo agregado criado com a mesma combinação declarada em `identity.fields` é recusado
  pelo banco** — antes, dois iguais eram aceitos em silêncio. Vale para os agregados criados **a partir
  de agora**: os anteriores não foram verificados e podem conter repetições, como a entrada 1.28 já
  advertia.

## 1.32 — 2026-09-13

- **Datas são normalizadas na entrada do comando, e os dois endpoints passam a devolver a mesma string.**
  Antes, a data do cliente atravessava a plataforma crua: o endpoint de agregado a devolvia como veio — com
  fuso, com fração, com espaço — e o de projeção devolvia a forma do banco. O mesmo instante em duas
  grafias. Agora todo `Timestamp` sai como `2026-09-12T20:19:09` (UTC) e todo `Date` como `2026-09-13`, em
  [persistence-crs/spec/model-format.md](persistence-crs/spec/model-format.md).

- **Inclusive a data que a regra de negócio devolve.** A resposta do processador é mesclada depois de o
  comando ser lido, e passa pela mesma normalização.

- **`Date` não tem conversão de fuso:** vale o dia como escrito.

- ⚠️ **Mudança visível:** o carimbo automático (`whenAttribute`) no endpoint de agregado passa de
  `2026-09-12 20:19:09` para `2026-09-12T20:19:09` — igual ao que a projeção já devolvia.

- **A documentação de datas foi para onde cada leitor procura, com exemplo:** a regra e a tabela de
  formas aceitas em [spec/model-format.md](persistence-crs/spec/model-format.md); um corpo de comando com
  data em [endpoints/comando.md](persistence-crs/endpoints/comando.md); o estado do agregado com datas em
  [endpoints/agregado-leitura.md](persistence-crs/endpoints/agregado-leitura.md); e **como converter para
  o horário de Brasília no front** em
  [persistence-q/endpoints/consulta.md](persistence-q/endpoints/consulta.md#resposta) — com o erro de
  esquecer o `Z`, que desloca 3 horas em silêncio.

- **Vigência:** em teste desde `yc-interpreter:amd64-260913c` (`yc.cqrs-c@0a5c450`, `yc.dbr-driver@0334d08`).
  Produção ainda não.

- ⚠️ **A imagem anterior, `amd64-260913b`, trazia a normalização com um defeito:** a data com `T` era recusada
  pelo driver do banco na **criação** de registro — o comando respondia `200` e a projeção nunca
  aparecia. Transições funcionavam. Consertado em `amd64-260913c` e validado com dado real. Se você criou
  registro com data nesse intervalo e a linha não apareceu, **não recrie**: a mensagem está guardada e é
  reprocessável.

## 1.31 — 2026-09-13

- **Carimbos de tempo são gravados e devolvidos em UTC, sem fuso — agora escrito.** A conversão para o fuso
  de quem lê (`-03:00`, no Brasil) é do front. Não é convenção escolhida: é o que está gravado, medido nos
  serviços e nos bancos. Um `2026-09-12T20:19:09` devolvido significa 20:19 UTC, 17:19 em Brasília. Em
  [persistence-q/query-controls.md](persistence-q/query-controls.md#filtrar-por-data-e-hora-date-timestamp).

- **Filtrar por coluna `Timestamp` passa a funcionar.** Respondia `510` para praticamente qualquer valor:
  só um formato era aceito — com espaço **e fração obrigatória** —, e nem o valor que a própria consulta
  devolve podia ser mandado de volta. Passam a valer sem fuso (lido como UTC), só data, com `Z` ou
  `-03:00` (convertido para UTC) e epoch em milissegundos. Formato irreconhecível vira `400` com a lista
  do que vale.

- ⚠️ **O erro mais fácil de cometer está em destaque:** mandar hora local sem fuso. `"2026-09-13
  00:00:00"` é meia-noite **UTC** — 21:00 do dia anterior em Brasília. A seção traz o filtro de um dia
  inteiro em Brasília com o fuso junto.

- **Vigência:** em teste desde `yc-interpreter:amd64-260913b` (`ufrn.loco3@66652cf`) — o filtro funcionava nessa
  imagem; a criação com data, só a partir de `amd64-260913c`. Produção ainda não.
  Onde a imagem for anterior, só `"2026-09-13 00:00:00.000"`, com a fração e já em UTC.

## 1.30 — 2026-09-12

- **Dá para filtrar pelos campos de dentro de um atributo `Json`, e agora isso está escrito.** A
  capacidade existia e não constava em lugar nenhum da documentação: o critério aceita um nível a mais,
  com os campos internos do valueObject. Em
  [persistence-q/query-controls.md](persistence-q/query-controls.md#filtrar-por-campo-dentro-de-um-atributo-json).

- **As duas formas do valueObject passam a funcionar.** A escrita sempre aceitou objeto (`single`) e
  lista de objetos (`multiple`), e a leitura devolve as duas — mas o filtro só sabia lidar com lista, e
  **falhava** quando a coluna guardava um objeto. Quem modelou um valueObject `single` não conseguia
  consultar por dentro dele.

- **Passam a valer `neq`, `gt`, `gte`, `lt`, `lte` e `in`**, além de `eq`, `like` e `ilike`. Operador
  fora da lista continua sendo `400` que nomeia o operador — a lista cresceu, o silêncio não voltou.

- ⚠️ **O tipo do valor que você envia decide a comparação.** `{"gt": 10}` compara como número; `{"gt":
  "10"}` compara como texto, e aí `"9"` é maior que `"10"`. É a única informação de tipo disponível — o
  modelo declara a coluna como `Json` e não descreve o que existe dentro. **As aspas mudam o resultado.**

- **Coluna vazia não casa com nada, nem com `neq`** — e isso teve de ser consertado antes de sair.
  Ausência de valor respondia **duas coisas diferentes** conforme estivesse gravada como lista vazia ou
  como nula: a nula aparecia num filtro "diferente de". Agora as duas ficam de fora, igual.

- **Vigência:** em teste desde `yc-interpreter:amd64-260913` (`ufrn.loco3@6152345`). Produção ainda não.

## 1.29 — 2026-09-12

- **Passar `unique` de `false` para `true` deixou de ser recusado pelo forger — quem julga duplicata é
  o banco.** A recusa anterior dizia "requires all existing values to be unique" e **nunca consultava a
  tabela**: recusava também com a tabela **vazia**, que é o caso mais comum de quem está modelando. Pior,
  trancava o sistema contra si mesmo, porque a conferência de chave manda marcar o atributo como
  `unique` quando o agregado declara `identity.fields` de um campo — a instrução da recusa era proibida
  pela validação seguinte, e quem a seguisse não tinha saída. Vale para atributo e para associação.

- **A recusa da conferência de projeção passa a dizer COMO SAIR, e não só a causa.** O dataschema fica
  em `MODELING` de propósito, mas **fechar de novo dá a mesma recusa**: a única saída é retirar a
  declaração (`_conf.projectionOf: []`) e fechar. É o oposto do que quem está corrigindo tenta fazer,
  então ninguém descobre por tentativa — e até descobrir, o contexto fica inoperante. Em
  [forger/erros.md](forger/erros.md#projeção-que-não-confere-com-o-modelo-de-escrita--400-na-volta-a-running).

- **Vigência:** `forger@7e32720`, em teste desde `yc-composer:amd64-260912e`.

## 1.28 — 2026-09-12

- **A conferência de chave passou a olhar os DOIS lugares também quando `identity.fields` está vazio.**
  A versão anterior recusava `unique` num atributo sem lastro, mas deixava passar `_conf.uniqueKey` — é a
  mesma unicidade sem respaldo no modelo de escrita, só declarada no outro lugar, e é justamente a forma
  que uma chave composta usa. Bastaria um agregado esvaziar o `identity.fields` para a projeção seguir
  impondo a chave composta em silêncio, que é a classe de defeito que esta conferência existe para pegar.
  Quadro atualizado em
  [forger/endpoints/entity.md](forger/endpoints/entity.md#a-chave-identityfields-do-agregado-contra-a-da-projeção).
  **Vigência:** `forger@e95f65c`, em teste desde `yc-composer:amd64-260912d`.

## 1.27 — 2026-09-12

- **A conferência da projeção passa a cobrir também a CHAVE, e ela mora em dois lugares conforme a
  cardinalidade.** O `identity.fields` do agregado é o espaço de chave do modelo de escrita; na projeção,
  chave de **um** campo se declara no atributo (`unique: true`) e chave de **dois ou mais** em
  `_conf.uniqueKey`, que é o lugar da composta e exige 2+ atributos. A conferência segue essa divisão em
  vez de olhar sempre para o mesmo campo. Em
  [forger/endpoints/entity.md](forger/endpoints/entity.md#a-chave-identityfields-do-agregado-contra-a-da-projeção).

- **O caso que motivou:** um agregado deixou de exigir chave natural — `identity.fields` virou vazio —
  e a coluna continuou única na projeção. O segundo registro legítimo nunca materializava, sem erro
  visível a quem chamou. Agora `unique` sem lastro no `identity.fields` é recusado no fechamento da
  edição.

- **Dois limites ditos com todas as letras, porque calar seria pior:** com **dois ou mais** agregados em
  `projectionOf` a conferência de chave é **pulada** — cada agregado tem o seu `identity.fields`, e
  uni-los inventaria uma chave que nenhum declarou; e a conferência compara **definição com definição**,
  então **índice único já existente no banco** que tenha saído da definição **não é alcançado** — mudar
  o modelo não derruba índice criado antes.

- **Vigência:** `forger@eb82d28`, em teste desde `yc-composer:amd64-260912c`.

## 1.26 — 2026-09-12

- **A entity passa a poder declarar de que agregados ela é projeção — `_conf.projectionOf` — e o
  fechamento da edição confere as duas coisas contra o modelo de escrita.** Até aqui a tabela de leitura
  e a definição de escrita descreviam a mesma coisa, eram publicadas por caminhos diferentes, e **nada
  as confrontava**: a divergência só aparecia quando um evento tentava gravar, e aí não havia conserto —
  o comando já respondera `200`, a projeção falhava depois, e reemitir o comando falha com o agregado em
  outro estado. Em [forger/endpoints/entity.md](forger/endpoints/entity.md#declarar-que-a-entity-é-projeção--_confprojectionof-regra),
  com as recusas em [forger/erros.md](forger/erros.md#projeção-que-não-confere-com-o-modelo-de-escrita--400-na-volta-a-running).

- **São dois sentidos, e faltar é muito pior que sobrar.** *Teto*: a projeção não pode declarar atributo
  que agregado nenhum dos nomeados escreve — o efeito é coluna órfã, sempre vazia. *Piso*: a projeção
  tem de declarar **tudo** o que eles escrevem, carimbo de evento incluído — sem a coluna, o motor
  recusa a gravação **inteira** e a linha nunca materializa. Por isso **a projeção não pode ser mais
  estreita que o agregado**: não é escolha de desenho, é que uma chave ausente derruba a gravação toda,
  não só aquele campo.

- **A conferência roda no fechamento da edição, e não na publicação de cada artefato.** A entity e o
  `.model.json` são publicados por caminhos diferentes e em **qualquer ordem**; conferir um contra o
  outro no ato de publicar recusaria sequência legítima, porque o segundo artefato ainda não existe. Na
  transição `MODELING → RUNNING` os dois estão na mesa. A recusa é `400`, **nada é gravado**, e o
  dataschema **continua em `MODELING`**.

- **O item de `projectionOf` é o `type` do agregado, não a chave do mapa `aggregate`.** No `.model.json`
  o agregado aparece sob chave composta (`"ensino.aula"`) e tem um campo `"type": "aula"`; o roteamento
  da projeção usa o `type` cru. A recusa lista os **dois** vocabulários, porque o erro provável é copiar
  o que se vê no arquivo.

- **É opt-in, e isso é o que protege quem já existe:** entity sem `projectionOf` não é conferida, e
  nenhum dataschema publicado hoje passa a ser recusado. **Vigência:** a partir da imagem que carregar
  `forger@04ee971` — em teste desde `yc-composer:amd64-260912`.

- **Corrigido: recurso inexistente respondia `510 "Falha inesperada, solicite suporte."` em vez de
  `404`.** Valia para entity, dataschema, atributo e associação não encontrados — oito lançamentos do
  mesmo controller, todos sem o prefixo de status que o tradutor de erro usa para decidir o código. Quem
  integra não conseguia distinguir "não existe" de "o serviço quebrou", e `510` manda procurar suporte
  por uma condição perfeitamente normal. O catálogo já documentava `404`; era o comportamento que estava
  errado. **Vigência:** `forger@5c13391`, em teste desde
  `yc-composer:amd64-260912b`.

## 1.25 — 2026-09-10

- **O que separa teste de produção são dois critérios, não um** — e o documento não dizia nenhum dos
  dois. [Arquitetura](01-arquitetura.md) ganha a seção *Teste e produção — o que separa um do outro*, na
  Fase 3: a **escrita** se separa pela **superfície** (o prefixo `/t/` entra numa instância de teste do
  motor, que escreve no event store de teste); a **leitura** se separa pelo **tenant**, e não por nome
  ou instância de banco — dois tenants podem ter o mesmo modelo de leitura, um de teste e outro de
  produção, materializados até no mesmo banco.

- **Por que a lacuna importava:** sem esse critério escrito, é natural inferir o ambiente do lugar onde
  o dado está — "esta linha está no banco X, logo é produção". A inferência é inválida, e leva a tratar
  como delicado um dado de teste, ou o contrário. A pergunta que classifica é **de que tenant é a
  linha**; o tenant de teste existe desde o começo, o de produção só quando o sistema vai ao ar.

## 1.25 — 2026-09-12

- **"O comando respondeu `200` e a linha não apareceu" ganhou seção própria, com a receita para achar a
  causa.** É o sintoma mais caro da plataforma, e o mal-entendido está no `200`: ele responde pela
  **escrita**. A projeção é aplicada depois, a partir de uma fila, e quando falha não há para quem
  responder — quem chamou já foi embora. A seção diz o que fazer nessa ordem: conferir a projeção depois
  de qualquer transição nova, procurar o rastro no log de serviço, e ler o que voltou. Em
  [persistence-crs/erros.md](persistence-crs/erros.md#o-comando-respondeu-200-e-a-linha-não-apareceu),
  com ponteiro do [persistence-q](persistence-q/README.md).

- **A busca virou uma palavra só: `NAO-MATERIALIZOU`.** A mesma classe de falha saía sob três termos
  diferentes, conforme o caminho — projeção do tenant, projeção entre contextos, saga —, e o endpoint de
  logs recebe o termo **na própria rota**. Quem errava a palavra recebia `204`, que é indistinguível de
  "não houve falha": foi assim que um cliente concluiu que a falha era silenciosa quando ela estava
  registrada sob outro nome. **Vigência:** em teste desde `yc-interpreter:amd64-260913`
  (`persistence-crs@9bc1b28`); em produção, os três termos antigos continuam sendo o caminho.

- **Registrado também que `204` na busca de log significa "não achei esse termo"** — nunca "não houve
  falha". A distinção não era óbvia e custou uma investigação inteira.

## 1.24 — 2026-09-10

- **Pare de invalidar cache à mão: a plataforma já repõe o modelo sozinha.** Até esta versão, a
  documentação do [persistence-crs](persistence-crs/README.md#depois-de-alterar-o-modelo) e do
  [persistence-q](persistence-q/README.md) mandava, depois de alterar um modelo, **apagar duas chaves de
  cache** antes de republicar. Era **trabalho desnecessário**: fechar a edição do dataschema
  (`MODELING` → `RUNNING`) já republica o modelo de leitura, e republicar o `.model.json` já sobrescreve
  o de escrita. Quem seguia aquele texto fazia uma operação delicada, à mão, sem precisar. **Se é o seu
  caso, pode parar.**

- **E são dois modelos, não duas cópias do mesmo** — o que a redação anterior escondia. O **de escrita**
  (agregados e comandos) e o **de leitura** (projeções) têm gatilhos diferentes e não se atualizam
  juntos. A seção agora diz, numa tabela, o que repõe cada um.

- **O que morde não é editar entities: é deixar a edição aberta.** Enquanto o dataschema está em
  `MODELING` o modelo de leitura não existe, e a consulta falha com `510`. Ele volta ao fechar. Isso não
  estava dito em lugar nenhum, e a ausência fazia o `510` parecer defeito.

- **A edição de um schema passa a fechar o tenant inteiro.** Até aqui, entrar em edição fazia a consulta
  falhar e **o comando continuar sendo aceito** sobre um modelo em remodelagem. Agora a janela recusa os
  dois. O mecanismo, o roteiro e o pré-requisito para voltar a `RUNNING` estão em
  [forger/dataschema](forger/endpoints/dataschema.md#o-que-a-transição-faz-com-o-modelo-no-cache), que é
  a fatia de quem publica e remove os modelos.

- **A cópia em memória de cada instância deixou de existir na instância de teste.** Até 2026-09-10 cada
  instância guardava o modelo por até uma hora, e uma alteração podia "pegar" numa e não noutra. No
  `tinterpreter`, desde a imagem `amd64-260910`, essas cópias estão **desligadas**: o modelo é relido a
  cada requisição e **republicar passa a valer na requisição seguinte**. Onde continuarem ligadas, a
  defasagem de até uma hora ainda vale.

## 1.23 — 2026-09-09

- **Uma entity pode declarar que um papel lê apenas as linhas de que o usuário é titular.** Até aqui o
  controle de acesso só sabia dizer *"este papel lê esta tabela"* ou *"não lê"* — não havia como dizer
  *"lê só o que é dele"*, e a consequência era que qualquer usuário final autenticado lia a tabela
  inteira de dados pessoais dos demais. A declaração é `accessControl.scope`, e as duas metades estão
  documentadas onde cada uma acontece: **como declarar** em [forger — entity](forger/endpoints/entity.md)
  e **o efeito na consulta** em [persistence-q](persistence-q/README.md#recorte-de-leitura-por-titular).

- **A seção do recorte deixou de ser lista de consequências e virou percurso.** Ela respondia *"o que
  acontece se…"* sete vezes e nunca *"como eu faço"*. Agora vai do modelo declarado à resposta, com a
  requisição no meio — e ganhou o que faltava para modelar sem errar: **o que torna uma linha "sua"**, a
  tabela-verdade de `read` × `scope`, e **como o processador deve ser escrito**.

- **`scope` nunca concede acesso, só estreita o que o `read` já permitiu.** Era a regra que amarrava
  tudo e não estava escrita em lugar nenhum: papel fora do `read` não lê e portanto nunca chega ao
  recorte; papel no `read` e fora do `scope` lê a tabela inteira. Sem ela, *"acumular papéis amplia"*
  soava arbitrário em vez de decorrer da regra.

- **⚠️ Atributo de titular vazio torna a ficha invisível para o próprio dono** — com `200` e lista
  vazia, indistinguível de *"não existe"*. É a armadilha de modelagem mais provável do recurso, e ela
  vale especialmente quando a ficha é cadastrada por outra pessoa. Está em
  [o que torna uma linha "sua"](persistence-q/README.md#o-que-torna-uma-linha-sua).

- **Usar o token do usuário num processador que precisa ver dado de terceiro devolve lista vazia com
  `200`** — não um erro. Quando a entity é recortada, aquele token restringe a leitura ao próprio
  usuário. Para ver além, o caminho é o endpoint interno de cluster.

- **Errata em `identity.fields`: a garantia prometida não existia, e agora existe.** O texto afirmava
  que a combinação declarada era única e que *"não pode haver dois registros com a mesma combinação"* —
  **nada no processamento do comando lia esse campo**, e dois agregados iguais eram aceitos. A partir de
  `amd64-260909c` a combinação **é imposta na criação**. Consequência para quem já tem dados: **os
  registros criados antes não foram verificados** e podem conter repetições. Ver
  [identidade e unicidade](persistence-crs/spec/model-format.md#identidade-e-unicidade-identity).

- **E como escolher os `fields`, que faltava.** A pergunta não é *"quais campos são obrigatórios"*, é
  **"o que faz dois destes serem o mesmo?"**. Com a armadilha por extenso: **recriar depois de encerrar
  costuma ser legítimo** — o aluno que sai da turma e volta no semestre seguinte é matrícula nova, e uma
  chave que não os distingue passaria a recusar operação correta.

- **Toda afirmação sensível a versão passou a ser datada por versão, e não por expectativa.** Duas vezes
  no mesmo dia um texto envelheceu em horas: uma ressalva de indisponibilidade que a implantação
  desmentiu, e uma errata que a implementação desmentiu. Doc ausente faz perguntar; **doc errada faz
  agir**.

## 1.22 — 2026-09-09

- **O br-service tem TRÊS contratos, não um — e a doc apresentava um só.** O serviço é acionado de três
  lugares (regra de negócio no caminho do comando, coordenação por fila, projeção cross-contexto por
  fila) e os três mandam **corpo diferente**, entregam **número diferente de argumentos** ao processador
  e esperam **forma de resposta diferente**. A fatia ganha um documento que é o eixo disso,
  [br-service — os três contextos de invocação](br-service/contextos.md), e o guia passa a ser porta de
  entrada por pergunta.

- **O envelope `processedData` é obrigatório nos dois contextos assíncronos e proibido no síncrono.**
  Esta é a correção mais cara da versão: o guia documentava só a forma **sem** envelope e os exemplos só
  a forma **com** envelope — cada um certo sobre um contexto e errado sobre o outro, e nenhum dizia de
  qual falava. Um processador de coordenação que devolve o objeto direto recebe `200` e o comando-alvo
  **nunca nasce**, sem erro em lugar nenhum.

- **Não existe fan-out de coordenação.** Uma coordenação emite **um** comando, nunca uma lista — e
  `targetCommand` ausente faz a saga ser descartada em silêncio, com a mensagem confirmada. Quem
  esperava encerrar N filhos a partir de um cancelamento não tinha como saber que o mecanismo não
  existe.

- **Na projeção, `aggregateid` é obrigatório** no objeto devolvido, e a chave tem de ser o nome da
  **projeção de destino** — é o que decide entre criar e atualizar a linha.

- **`accessControl` visto de dentro do processador ganha documento próprio**
  ([br-service — acesso a dados](br-service/acesso-a-dados.md)): com que identidade ler, por que usar o
  token do usuário para validar contra dado de **terceiro** devolve **lista vazia com `200`** — e não um
  erro —, quais controles de acesso mordem em que momento, e o diagnóstico reproduzível para o sintoma
  "comando `200`, processador ok, **projeção não aparece**". Vale a partir de `amd64-260909b`; a
  ressalva de que o controle de escrita está no artefato e **não foi exercitado** está escrita lá.

- **O `400` do br-service não é o que o cliente final vê.** No contexto síncrono, a falha do processador
  chega ao cliente como **`510`**. Quem tratava `400` nunca encontrava a mensagem do processador.

- **`authToken` e `tenantIds` passam a constar do contrato de fio** ([executar função](br-service/endpoints/br.md)
  e o OpenAPI da fatia): são eles que decidem **quantos argumentos** o processador recebe, e estavam
  ausentes do corpo publicado. E o `authToken` **nunca** existe em contexto assíncrono — não é "pode não
  haver".

## 1.21 — 2026-09-06

- **Errata na doc da borda: cada verificação assina com um cabeçalho próprio.** A versão 1.20 dizia
  que resposta da borda se reconhece por `X-Blocked-By`. **É falso para tamanho e para vazão:** um
  `413` da borda traz `X-Size-Limit-Exceeded` (com `X-Max-Size-Allowed` e `X-Actual-Size`), e um `429`
  traz `X-RateLimit-…`. Quem procurasse `X-Blocked-By` num `413` não o acharia e concluiria que a
  resposta veio do servidor de entrada — errando exatamente no discriminador que a página existe para
  dar.

- **Insistir depois do `429` muda o código para `403`.** Origem que continua chamando é banida por
  **7 dias** e passa a receber `403` com `X-RateLimit-…`, não `429`. Cliente que só trata `429` vê o
  erro mudar de natureza sem explicação.

- **A ordem das verificações não é a intuitiva, e muda o erro que você recebe.** A checagem de rota é
  das **últimas**, não das primeiras: caminho inexistente **com corpo grande** recebe `413`, não
  `404` — e como caminho desconhecido cai no teto mais restritivo, o `413` aparece com folga. Quem
  receber `413` em rota nova deve conferir **se a rota está publicada** antes de olhar o payload.

- **`403` tem quatro origens distintas**, e os cabeçalhos as separam — inclusive uma que **não é da
  borda**: `403` sem nenhum cabeçalho `X-` vem do servidor de entrada, que recusa caminho sem rota
  publicada antes de a requisição chegar à borda. Correção diferente, lugar diferente.

- **Nem todo serviço fica atrás da borda.** O de arquivos estáticos responde por domínio próprio.
  Ausência de cabeçalho da borda ali **não** significa que ela deixou passar — significa que ela
  nunca viu a requisição.

- **A isenção de cabeçalho para canal persistente vale para caminhos nomeados**, não para "qualquer
  canal": a 1.20 generalizava, e abrir canal em outra rota é recusado como qualquer requisição.

## 1.20 — 2026-09-06

- **A borda ganha documentação própria, e ela responde a uma pergunta que hoje não tem resposta:
  quem produziu este erro?** Uma recusa da borda e uma recusa do serviço chegam pelo mesmo canal e,
  em vários casos, com o **mesmo código HTTP** — e quem investiga procura o defeito no serviço que
  nunca foi chamado. O novo [catálogo de erros da borda](gateway/erros.md) dá o discriminador: os
  cabeçalhos `X-Blocked-By` e `X-Blocked-Reason` só existem em resposta gerada pela borda. `404` com
  eles é rota não reconhecida antes do encaminhamento; `404` sem eles é recurso inexistente dentro do
  serviço. Vale igual para o `413`, que pode vir da borda ou do proxy à frente dela.

- **A regra de um só cabeçalho de identificação passa a estar escrita.** Toda requisição carrega
  `X-Tenant-Id` **ou** `X-Forger-Credential` — **nunca os dois, nunca nenhum** —, e qual dos dois
  depende da rota: execução exige o tenant, administração exige a credencial, autenticação aceita
  qualquer um. Mandar os dois não é mais permissivo: é `400`. Era o erro mais comum contra a borda e
  só estava documentado de lado, dentro da página de outro serviço.

- **Errata de comportamento:** desde 2026-09-04 a borda **põe o motivo no corpo** quando a recusa é
  erro de quem chamou (cabeçalho ausente, cabeçalhos conflitantes, formato inválido). Detecção de
  ataque continua opaca de propósito. Descrições de que a borda responde sempre com corpo vazio
  estão desatualizadas.

- **Escopo declarado:** a borda **não tem endpoint próprio exposto ao cliente**, então não há
  `endpoints/` — os endpoints administrativos dela são restritos por origem e ficam fora da
  convenção, que cobre apenas endpoints autenticados e expostos ao cliente. Segue o precedente de
  `cache`, componente sem rota pública que também é documentado por guia.

## 1.19 — 2026-09-05

- **A resposta passa a dizer quando veio cortada.** Toda consulta tem teto — o `_maxRegisters` que você
  mandou, ou o padrão (**500** no modo array, **1000** no modo objeto). Até aqui o corte era invisível:
  uma lista de 500 itens era indistinguível de uma tabela com 500 registros, e a tela mostrava uma parte
  acreditando ser o todo. Agora, **quando há mais além do teto**, o item da resposta traz
  `_truncated: true` e `_maxRegisters`. A marca só aparece quando sobrou algo — **a ausência dela é a
  garantia de que a lista está inteira**, inclusive quando ela tem exatamente o tamanho do teto. Ao
  percorrer as chaves do item, pule as que começam com `_`: o rótulo da entidade é a que não começa.

- **`_count` devolve `totalRegisters` — o campo que a doc prometia e o código nunca escrevia.** A
  contagem vinha como número solto sob o rótulo, e a constante do nome existia sem nenhum uso: quem
  seguia a doc procurava um campo que não chegava, sem erro para denunciar. Agora a resposta é
  `{"<rótulo>": {"totalRegisters": N}}`, respeitando o mesmo filtro da consulta. É o caminho para saber
  quantos existem antes de decidir como paginar.

- **`204` volta a existir no modo objeto.** A decisão usava o número de **consultas** do lote, que é
  sempre ≥ 1 — então resultado vazio saía como `200` com `[{"<rótulo>": []}]`, contrariando a garantia
  publicada. O modo array já fazia a verificação certa; agora os dois fazem.

- **A seção "Garantias da resposta" dizia "registros encontrados", e isso afirmava completude.** Sob
  truncamento a frase era falsa, e a página do endpoint sequer mencionava a existência de um teto — o
  aviso morava só em `query-controls.md`, e o ponteiro daqui apontava para o vazio. A garantia foi
  reescrita, o teto e a marca de corte entraram na página do endpoint, e a descrição do `200` no
  contrato de máquina (`openapi.yaml`) deixou de omiti-los.

- **`_associations`, `_populating`, `_level` e `_as` saíram da doc: nenhum deles é lido pelo código.**
  A página os descrevia como o jeito de popular relacionados, inclusive com "profundidade de
  população" — os quatro eram inertes, e como toda chave `_` é isenta da validação de vocabulário, nem
  `400` havia. No lugar entrou o mecanismo real: a associação vem junto quando entra no critério, como
  objeto aninhado sob o nome dela.

- **Critério de associação com mais de um item passa a ser `400`.** Só o primeiro era visitado; os
  demais eram descartados em silêncio e a resposta parecia completa. Enquanto atender vários não for
  possível, a recusa é explícita — "envie uma consulta por item".

## 1.18 — 2026-09-05

- **Os controles de consulta são irmãos do rótulo, não filhos dele — a doc dizia o contrário.** A página
  mandava pôr `_paging`, `_sorting`, `_count`, `_connective` e `_cache` **dentro** do objeto do rótulo;
  o motor os lê no **mesmo nível** do rótulo. Quem seguiu a doc não recebeu erro: o controle era
  **ignorado em silêncio** e a consulta rodava com o padrão — página de 50 virava a página padrão,
  `OR` virava `AND`. A validação de nome de atributo não pega isso, porque isenta toda chave `_`. É a
  correção mais importante desta revisão: qualquer cliente escrito pela página anterior está com os
  controles inertes. Atualizados [`persistence-q/query-controls.md`](persistence-q/query-controls.md) e
  [`persistence-q/endpoints/consulta.md`](persistence-q/endpoints/consulta.md).

- **Controle que a plataforma não vai honrar passa a ser `400` na entrada.** Sete situações que antes
  saíam como `510` de origem obscura, ou — pior — rodavam devolvendo coisa diferente da pedida:
  `_connective` fora de `AND`/`OR` maiúsculo corrompia o filtro; `_paging` pela metade (inclusive `{}`)
  produzia consulta **sem limite nenhum**, trazendo a tabela inteira; `_sorting` na forma plana era
  aceito e a consulta saía **sem ordenação**, sem aviso; `_order` fora de `ASC`/`DESC` e `_orderBy` fora
  do modelo iam crus para dentro da ordenação; `in` com lista vazia estourava; operador diferente de
  `eq`/`like`/`ilike` num atributo `Json` virava **igualdade em silêncio** — quem pedia `gt` recebia o
  resultado de `=`. E `_count` numa consulta simples produzia consulta inválida. Todos recusados ou
  corrigidos, com mensagem que nomeia o controle e diz a forma esperada.

- **O que o motor sempre fez e a página nunca contou.** Passa a estar documentado: o operador
  `distinct`; o limite padrão quando `_paging` é omitido (**500** no modo array, **1000** no modo
  objeto) — omitir não traz tudo; o `%` **obrigatório** em `like`/`ilike` e a restrição a atributo
  textual; o `%` num valor simples virando busca textual **sem você pedir**; a forma indexada do
  `_sorting` e o fato de só `"0"`, `"1"` e `"2"` serem lidos; entidade particionada **ignorando** o seu
  `_orderBy`; a **faixa** formada por dois operadores no mesmo atributo (só `gt`/`gte` com `lt`/`lte`) e
  a chave `CONNECTIVE` em maiúsculas que inverte a junção dela; o `_connective` ser **global** e
  propagar para associações e componentes; valor vazio não virando filtro **nem coluna** no resultado; o
  `_ttl` obrigatório com `_cache: use`; `_cache` sem `_behavior` sendo ignorado e comportamento
  desconhecido sendo `400`.

- **`_cache`: a chave inclui os controles que você mandou, e o `evict` voltou a funcionar.** A chave da
  entrada é formada **antes** de `_paging`, `_sorting`, `_connective` e `_count` serem retirados — então
  a mesma consulta gravada **com** `_paging` explícito e relida **sem** ele produz chaves diferentes, e o
  resultado não é reaproveitado. O `evict` deixou de ser inócuo: ele e o `use` passaram a formar a chave
  do mesmo jeito, então a invalidação alcança o que foi gravado (desde que mandada com os mesmos
  controles). O aviso sobre o `use` foi reescrito para descrever o que de fato acontece: na **falta** a
  resposta vem **sem os registros e a consulta sequer é executada** (o serviço não distingue "não achei"
  de "achei"); no **acerto** o cliente recebe o invólucro da entrada; e no **modo objeto** ainda sobra um
  segundo item, porque a consulta roda mesmo assim.

- **O rótulo é o nome exato da projeção.** Os exemplos usavam o plural (`"pedidos"`), que só funciona se
  a projeção tiver sido modelada com esse nome. Corrigidos para o nome no singular, e a regra ficou
  escrita: rótulo fora do modelo é `400`, com a lista dos nomes declarados na mensagem.

- **O estado `RUNNING` é conferido uma vez por tenant em cada instância, não a cada consulta.** A página
  apresentava a checagem como se valesse por requisição. Não vale: depois da primeira requisição daquele
  tenant, a instância continua atendendo sem reavaliar o estado. Então **voltar o modelo para edição não
  interrompe** quem já está sendo atendido, e a mesma mudança pode "pegar" numa instância e não noutra.
  Atualizado [`persistence-q/README.md`](persistence-q/README.md).

## 1.17 — 2026-09-05

- **Atributo fora do modelo agora é `400` — antes a consulta devolvia tudo.** A página de consulta já
  dizia que nome desconhecido dava erro; não dava. O motor percorre o vocabulário da entity e pergunta se
  o pedido tem aquilo, então o nome que não existe nunca era visitado: o filtro sumia e a consulta rodava
  sem ele. Quem escrevia `cpff` por engano não recebia erro nem lista vazia — recebia **todos** os
  registros, acreditando ter filtrado. Agora os nomes desconhecidos são recusados juntos, numa só
  mensagem, com a lista dos declarados. Chaves de controle (`_`-prefixadas) seguem livres.

- **Rota nova: `POST /e/by` — remoção por predicado.** Até aqui o `/e` só apagava pela chave primária:
  quem mandasse qualquer outro critério recebia `200` e **nenhuma linha era removida**, em silêncio,
  porque o montador acrescentava uma condição sobre `id` que nunca casava. A rota nova apaga pelo critério
  informado, e por apagar **N linhas de uma vez** tem contrato próprio: `where` vazio é recusado,
  `_connective` é explícito (no `/e` o `AND` implícito inverte o resultado de quem esperava `OR`),
  `_maxRows` é obrigatório e a contagem acontece **antes** — se o filtro casar mais que o teto, a resposta
  é `409` e nada é apagado —, e `_dryRun` é `true` por padrão, então a primeira chamada mostra quantas
  linhas casariam sem tocar em nada. Nova página
  [`persistence-crs/endpoints/remocao-por-predicado.md`](persistence-crs/endpoints/remocao-por-predicado.md),
  indexada no `llms.txt` e no guia do serviço.

- **`valueObject`: duas formas, e só essas duas — e escalar passa a ser `400`.** `single` é **um
  objeto**; `multiple` é **um array de objetos**. Vale para as duas maneiras de declarar (grupo de campos
  e atributo tipado direto): a forma do valor é a mesma nas duas. **Escalar nunca** — nem solto, nem
  dentro de array —, então `"diassemana": ["terca"]` deixa de ser aceito. O que existe **dentro** do
  objeto continua sendo seu: um campo ou dez, com objetos aninhados se o domínio pedir; a plataforma
  cobra a forma, não o conteúdo, e o aninhamento chega intacto ao agregado e volta intacto na consulta.
  Num `multiple`, **um único item fora da forma reprova o comando inteiro** — não há aproveitamento
  parcial. Antes a escrita reduzia tudo a escalar e a leitura tentava ler toda coluna `Json` como lista;
  as duas pontas discordavam, e o encontro delas era a atualização da projeção — o primeiro comando
  gravava e o segundo quebrava. Atualizado
  `persistence-crs/spec/model-format.md`.

- **Consulta de logs: virou `POST`, o segredo vai no corpo, e ele é conferido contra o tenant.** Três
  mudanças no mesmo endpoint. (1) O que autoriza é o **segredo do seu tenant**, e ele é conferido **contra
  o `X-Tenant-Id`**: apresentar o segredo de um tenant pedindo o log de outro é `403` — antes, quem tivesse
  a chave lia o log de qualquer cliente trocando o cabeçalho. (2) O segredo saiu do cabeçalho e foi para o
  **corpo**, e por isso o verbo passou a ser `POST` — em caminho de URL o segredo apareceria em registro de
  acesso e em histórico de cliente. A operação continua sendo leitura. Corpo sem `secret` é `400`, não
  `403`. (3) A URL publicada omitia o segmento `c`: o correto é `/v3/persistence/c/logs/...` (produção) e
  `/v3/persistence/t/c/logs/...` (teste) — sem o `c` a borda devolve `404`. Entram também o `500` na tabela
  de erros e a correção sobre o caminho de fila, que **aparece** na consulta.

- **es-n: a garantia de entrega vale para a projeção do próprio contexto, não para os três destinos.**
  Nos despachos de `triggerProjection` e `triggerCoordination` a falha de publicação não segura o
  checkpoint e não há reentrega automática. E o envelope leva **os dados do evento**, não o estado atual
  do agregado — o es-n não reconstitui nada. Atualizado `es-n/README.md`.

## 1.16 — 2026-09-05

- **Escrita que não acha o alvo responde `404`, não `204` — 31 operações do orgid.** A 1.15 corrigiu um
  caso (`PUT /ua/role`); a varredura mostrou que o padrão era idiomático no serviço. `204` é família 2xx —
  sucesso sem corpo —, então uma escrita que falhava era **indistinguível de uma que gravou**: os dois
  respondiam 2xx e vazio, `response.ok` era `true` nos dois, e a mensagem de erro era descartada pelo
  próprio protocolo, que proíbe corpo em `204`. Agora cada `404` traz **o efeito que não ocorreu**, não só
  o objeto que faltou: `"account not found: the password was not changed."`, `"O papel informado não
  existe: nada foi removido."` Os dois casos mais perigosos que isso encerra: `DELETE` de papel inexistente
  (num `DELETE`, `204` **é** o código canônico de sucesso — a leitura era a oposta da correta) e
  `replace-master-account`, em que trocar a conta administradora de uma organização virava no-op
  silencioso. **`204` continua em leitura**, incluindo os `/exists`, onde `200`/`204` é o contrato e não um
  erro. Atualizados `orgid/erros.md` (linha `404` nova + nota), `orgid/README.md` (ciclo de vida) e as
  seções de escrita de `ua-papel.md`, `ua-conta.md`, `ua-associacao.md`, `up-conta.md`,
  `up-organizacao.md`, `up-associacao.md` e `publico.md`.

- **⚠️ `/ua/open/role/owner/{owner}` é o único público do orgid fora do prefixo `/open/`.** Os segmentos
  estão invertidos, e por isso ele escapa de qualquer regra de autorização derivada de `/open/**` — no
  `OrgIdSecurityConfig` do orgid standalone ele **exige token apesar de documentado como público**. O
  `composer`, que é o que está implantado, libera os dois prefixos desde 2026-09-05. Registrado em
  `orgid/endpoints/publico.md` e `ua-papel.md`.

- **Duas correções de comportamento que a doc não trazia:** conta `/ua` nasce `PENDING` e **já loga** — o
  sign-in não checa `status`, e a ativação por hash serve para provar posse do e-mail, não como portão de
  acesso (`ua-conta.md`); e **registro não envia e-mail** — quem envia é o fluxo de hash e
  `/open/ua/account/e-mail/send`, contra provedor real com cota, o que desaconselha acioná-los em teste
  (`publico.md`).

## 1.15 — 2026-09-05

- **`PUT /ua/role` exige `id`, e a documentação não dizia.** O texto era "mesmos campos do POST" — e o
  POST **não tem `id`**. Quem seguia a doc ao pé da letra montava um corpo sem `id`, e o serviço
  respondia **`204`**: família 2xx, sucesso sem corpo. A mensagem "role not found." era descartada pelo
  próprio protocolo, e o chamador seguia achando que tinha configurado. Um cliente marcou dois papéis
  como públicos assim e perdeu tempo até descobrir que o valor no banco nunca mudara. A seção agora
  mostra o corpo com `id`, diz como descobri-lo (`GET /ua/role/by/name/{roleName}/owner/{roleOwner}`),
  e registra os códigos corretos: `400` sem `id`, `404` quando o papel não existe ou é de outro `owner`.
  O `204` foi corrigido no serviço na mesma data. Em `orgid/endpoints/ua-papel.md`.

## 1.14 — 2026-09-03

- **Correção de fato: não existe recuperação automática do modelo a partir do forger.** A documentação
  descrevia um *self-heal* — "se falta no cache, recupera do Forger e repõe" — que **não existe mais**: o
  serviço de implantação passou a ser o **único** publicador do modelo no cache, e o caminho de leitura
  **só lê**. Um miss é **parada** (`510`, "republique o modelo"), não um caminho lento que se resolve
  sozinho; e, como a entrada **não expira**, um miss significa "nunca publicado" ou "removido". Corrigido
  em `persistence-crs/README.md` (dono do fato) e `persistence-q/README.md`; consequência registrada em
  `03-fluxo-de-deploy.md` (a publicação é a única porta de entrada).
- **Regra nova: depois de um comando, espere antes de consultar.** O polling contra o serviço de consulta
  deve começar por um **atraso inicial em milissegundos** e reconsultar com tentativas limitadas — nunca
  disparar a primeira consulta junto com a resposta do comando. A razão passa a estar escrita: o
  mecanismo que persiste a **projeção** é **desvinculado** do que persiste o **agregado**, logo o `200`
  do comando **não afirma nada** sobre a projeção. Inclui a consequência que mais engana: uma falha na
  projeção **não aparece** na resposta do comando. Em `persistence-q/README.md`.
- **`_cache: "use"` marcado como não utilizável.** O controle está documentado, mas hoje erra nos dois
  caminhos: sem entrada, responde sem os registros **e a consulta nem executa**; com entrada, devolve o
  invólucro em vez do resultado. Enquanto não houver correção, a orientação é omitir `_cache` ou usar
  `"ignore"`. Em `persistence-q/query-controls.md`.
- **`envtype` é rótulo, não seletor.** O campo é obrigatório na criação do project, mas **não** escolhe
  banco, esquema, instância nem rota, e nenhum processamento o consulta — preenchê-lo com `PRODUCTION`
  não torna nada produtivo. Documentado como anotação administrativa, com ponteiro para a única forma
  de saber o destino real. Em `forger/endpoints/project.md`.
- **Nova seção: "descobrir para onde um tenant projeta".** O destino das projeções não está no modelo
  nem no `tenant-id`; vem do provisionamento. Documentado o percurso da cadeia
  `model → dataschema → database → dbconn` com os endpoints autenticados de cada passo, e o motivo:
  antes de qualquer ação com consequência sobre os dados de um tenant, é a cadeia que diz qual banco a
  ação alcança. Em `forger/README.md`.
- **Alterar `dbconn` não vale de imediato.** A conexão resolvida do tenant fica guardada em memória por
  um intervalo; até vencer, as requisições seguem usando endereço e credencial antigos — e uma falha de
  autenticação logo após a troca não significa que o novo valor está errado. Em
  `forger/endpoints/dbconn.md`.
- **Dois diagramas novos.** (1) *Como o `tenant-id` vira o banco de um cliente* — separa as duas
  resoluções que partem do mesmo `tenant-id`, a **conexão** (vem do forger) e o **modelo** (vem do
  cache), em `02-conceitos.md`. (2) *Qual banco de leitura, e quando isso é decidido* — mostra que o
  destino da projeção é resolvido **no consumo da fila**, a partir do `tenant-id` **da mensagem**, e
  portanto **depois** da resposta do comando, em `01-arquitetura.md` §Fase 3.

## 1.13 — 2026-09-02

- **`PUT` de entity: atualização parcial de verdade — ausente ≠ vazio.** A documentação já prometia
  *"campos omitidos são ignorados, não apagados"*, mas o serviço tratava propriedade **ausente** como
  pedido de reset ao default: um `PUT` que enviava só `accessControl` **apagava o `uniqueKey`** da
  entity, sem nada na resposta indicando a remoção. O mesmo mecanismo atingia `superEntity` (desfazia
  herança) e, no nível de atributo, derrubava `NOT NULL`/`unique` e apagava o comentário. Corrigido no
  serviço; o contrato agora é explícito:
  - propriedade **ausente** → ignorada (valor atual preservado);
  - propriedade com **valor vazio** (`[]`, `""`) → **limpa**;
  - `null` explícito conta como **ausente** (não é sentinela de limpeza);
  - `accessControl` é **substituído por inteiro**, não mesclado chave a chave (enviar só `read` reseta
    `write` para `["MASTER"]`);
  - `_conf` é **opcional** no `PUT` (segue obrigatório na criação).
- **`PUT` passou a responder com o que aplicou.** O `200` antes vinha **sem corpo**; agora traz
  `{entityName, valid, summary, totalChanges, applied[], skipped[]}`, com valor antigo e novo de cada
  propriedade alterada — uma alteração que remove constraint passa a dizê-lo.
- **Correção de fato:** `_conf.superEntity` e `_conf.superEntityStrategy` **são** atualizáveis; o BNF
  os listava como imutáveis.
- **Chave única: `attribute.unique` e `_conf.uniqueKey` são ortogonais e podem coexistir.** Documentado
  o que antes era conhecimento tácito: unicidade de um atributo isolado vs chave composta (2+ atributos).
  Combinar os dois é legítimo quando incidem sobre atributos **diferentes**; quando o **mesmo** atributo
  é `unique` e também está no `uniqueKey`, a composta é logicamente redundante (aceita, mas sem efeito
  prático além do custo). A ordem declarada em `uniqueKey` não é preservada.
- Atualizados: `forger/endpoints/entity.md` (novas seções "Chave única" e "Semântica do `PUT`: ausente
  vs vazio" + corpo da resposta), `forger/bnfs/update-entity-request.bnf`, `forger/openapi.yaml`
  (`EntityPartialUpdate`, `ChangeReport`, `ChangeEntry`).

## 1.12 — 2026-07-05

- **Contrato de identidade `id`: projeção (Long) vs agregado (UUID).** A projeção (read model) tem DOIS
  identificadores — `id` (**Long**, PK da linha) e `aggregateid` (**UUID**, o id do agregado;
  `projecao.aggregateid == aggregate.id`). Os endpoints persistence-crs (`/a/{bc}/{type}/{id}`:
  comando/transição, leitura de estado, `/history`) exigem o **UUID** (`aggregateid`); enviar a PK `id`
  (Long) → `510` "Invalid UUID string" (achado no E2E `biblioteca`). Atualizados:
  `persistence-crs/spec/model-format.md`, `.../erros.md`, `.../endpoints/agregado-leitura.md`,
  `persistence-q/README.md` + `exemplos.md` (exemplos corrigidos p/ `id`:Long + `aggregateid`:UUID),
  `02-conceitos.md`, `05-antipatterns.md`.

## 1.11 — 2026-06-27

- **orgid: novo campo obrigatório `client` na criação de organização.** `client` = **nome da empresa
  cliente** que contratou a plataforma (toda org deve sinalizar). Obrigatório em `POST /up/org` e no
  registro `POST /open/up/account` (`org.client`); **máx. 12 caracteres** (ausente/vazio ou >12 → `400`).
  Atualizados: `up-organizacao.md`, `publico.md`, `orgid/README` (conceito), `openapi.yaml`, `exemplos.md`.
- No `PUT /up/org`, `client` **não** é listado como editável (é definido na criação). *(Motivo interno,
  fora da doc: a alteração de `client` via PUT não persiste — defeito no serviço a corrigir.)*

## 1.10 — 2026-06-27

- **CORREÇÃO de fato (supersede 1.2/1.3): o `status` do dataschema É um gate operacional.** As versões
  1.2/1.3 documentaram `status` como "rótulo administrativo, sem gate" — **errado**. Verdade (confirmada
  pelo dono): há dois estados que **controlam** operação:
  - **`MODELING`** — esquema editável (criar/alterar `entity`); o modelo **não** é interpretado/executado
    (persistence-crs/persistence-q **não operam**).
  - **`RUNNING`** — esquema congelado (o **forger rejeita** alterar `entity`); persistence-crs/persistence-q
    **interpretam e executam** o modelo.
  - Para editar schema de sistema em operação: `RUNNING → MODELING → editar → RUNNING`.
- Arquivos atualizados: `forger/endpoints/dataschema.md` (gate substitui o parágrafo "sem gate"),
  `forger/endpoints/entity.md` (pré-condição `MODELING`), `persistence-crs/README.md` e
  `persistence-q/README.md` (pré-condição de runtime `RUNNING`), `03-fluxo-de-deploy.md` (passo 7
  "ativar"), `04-walkthrough.md` (passo 7b), `05-antipatterns.md` (gate nos dois sentidos).
- Origem: o gate vive nos serviços que interpretam o modelo (que ignoram `MODELING`); a recusa no forger
  é parte do contrato documentado.
- **Limites de nome atualizados:** dataschema **≤16** (era 12), entity/atributo/associação **≤24** (era
  12), superentidade **≤24** (era 64). Propagado a `forger/README`, `dataschema.md`, `entity.md`,
  `05-antipatterns.md`.
- **Rename:** `autenticacao.md → 06-autenticacao.md` (numeração); refs repontadas (`llms.txt`,
  `04-walkthrough`, `auth/README`, `auth/exemplos`, `orgid/README`).

## 1.9 — 2026-06-26

- **orgid · reescrita dos endpoints (por domínio, detalhe por endpoint).** A doc anterior misturava os
  domínios `/up` e `/ua` num mesmo arquivo e listava só a URL. Substituída por **arquivos por domínio**
  (`up-organizacao`, `up-conta`, `up-associacao`, `up-contrato`, `ua-conta`, `ua-papel`, `publico`),
  cada endpoint numa **subseção própria** com: **método HTTP**, **path-variables** (com significado),
  **cabeçalhos** (`Authorization`; sem `X-Tenant-Id`), **papéis** exigidos, **corpo** de POST/PUT
  (tabela de campos) e **resposta/status**. Índice do `orgid/README.md` e `llms.txt` repontados.
- Removidos os 6 arquivos antigos (`organizacao`, `conta`, `papel`, `associacao`, `contrato`,
  `registro-publico`); referências externas (README raiz, auth) repontadas para `publico.md`.
- Sanitização: omitidos campos que revelam nuvem/credenciais e o campo de bypass por segredo no envio
  de e-mail; identificador de pagamento mantido como termo genérico.
- **`/ua`:** a associação **conta-papel** (`/ua/account-role`) saiu de `ua-papel.md` para arquivo próprio
  `ua-associacao.md` (espelha o `up-associacao.md`); `ua-papel.md` fica só com **papel**.

## 1.8 — 2026-06-23

- **Novo serviço documentado: auth (emissão de token / login)** — `POST /up/sign-in`, `POST /ua/sign-in`,
  `GET /up/sign-in/renew`. Guia + endpoints + erros + exemplos + OpenAPI 3.1. auth **emite** o token de
  acesso (com identidade: usuário, papéis, organizações, tenants); os demais serviços **validam** (CP-12).
- Posicionado como **camada de identidade, par do orgid** (auth emite, orgid administra): 00-plataforma
  (8 serviços), 01-arquitetura, coordenação (CP-12), llms.txt, README.
- **autenticacao.md reconciliado:** a emissão do token agora aponta para o **auth** (não mais "fora de escopo").
- Sanitização: lib de token/criptografia, prefixos ofuscados, headers de rastreamento, padrão de sessão,
  hosts e segredos de token não documentados.

## 1.7 — 2026-06-23

- **forger (código): normalização de `schema.forWriteModel.name` na publicação do `.model.json`.** O
  armazém de escrita é universal; o forger impõe o valor canônico — se o JSON enviado não contiver um
  dos dois valores válidos, é convertido automaticamente (e, se ausente, definido). Doc atualizada
  (model-format, forger/model) — sem expor os valores reais (representados como `wdb.client`).

## 1.6 — 2026-06-23

- **Novo serviço documentado: filer (arquivos)** — upload/download/listar/remover de arquivos anexos a
  agregados. Guia + 4 endpoints + erros + exemplos + OpenAPI 3.1. Auth `Authorization`+`X-Tenant-Id`;
  RBAC por entidade (leitura/escrita). Chave `{org}-{project}-{entity}-{entityId}-{attribute}.{ext}`
  amarra o arquivo ao agregado; um agregado pode ter vários arquivos (por atributo).
- Posicionado como **serviço transversal**: 00-plataforma (7 serviços), 01-arquitetura, coordenação
  (CP-11), llms.txt, README.
- Sanitização: armazenamento de objetos/cache/infra abstraídos; `code` (chave de função) e detalhes
  de nuvem/rede não documentados.

## 1.5 — 2026-06-23

- **Novo serviço documentado: orgid (IAM)** — identidade e acesso (organizações, contas, papéis/RBAC,
  contratos). Guia + endpoints (organização, conta, papel, associação conta-papel-org, contrato,
  registro público `/open/*`) + erros + exemplos + OpenAPI 3.1. Dois domínios (`/up` plataforma, `/ua`
  externo) + público por design (`/open`). Valida token (não emite).
- Posicionado como **pré-requisito de identidade** (antes do forger): 00-plataforma (6 serviços),
  01-arquitetura (Fase 0), 03-fluxo-de-deploy (passo 0), coordenação (CP-8/CP-9/CP-10), llms.txt, README.
- Excluídos (não-públicos): endpoints internos de uso entre serviços (prefixos ofuscados), de teste e
  de observabilidade/administração.

## 1.4 — 2026-06-20

- **Convenção `_`-prefixo (metadados):** chaves de topo do `.model.json` começando com `_` (ex.:
  `_comment`, `_meta`, `_schemaVersion`) são metadados não-semânticos — o forger as **remove** (validação
  + JSON) e o grid de interpretação ignora. Use `_comment` para comentário livre; `comment` sem prefixo
  no topo quebra o forger (confundido com a chave do bounded context).
- Exemplos: `comment`/`$comment` de topo → `_comment` nos 6 modelos.
- Schema/`model-format.md`: reconhecem chaves de topo `_`-prefixadas; nota da exceção `attribute.comment`
  (semântico → comentário de coluna; permanece sem `_`).
- forger: o serviço de cache de modelo remove **recursivamente** toda chave `_`-prefixada (qualquer nível)
  (antes só `_schemaVersion`/`_meta`, top-level). Risco avaliado: nenhum consumidor lê `_x` do modelo. Requer rebuild/deploy.

## 1.3 — 2026-06-20

- **`persistence-q/query-controls.md`** (NOVO, verificado no código): operadores de predicado
  (`eq/neq/gt/gte/lt/lte/like/ilike/in`), `_connective` (AND/OR), `_paging`
  (`_maxRegisters`/`_firstRegister`), `_sorting` (`_orderBy`/`_order`), `_count`, `_cache`
  (`_behavior`: use/evict/ignore), e controles de associação (`_associations`/`_populating`/`_level`/`_as`).
  Era o maior gap real do corpus. Indexado em `consulta.md`, `README`, `llms.txt`.
- Itens da proposta (DEMANDA 2026-06-20) **não** portados por não se confirmarem no código: ciclo de
  estado do dataschema (MODELING→RUNNING→STOPPED), prereq `dataschema=MODELING` para entity, e
  "type-mapping enum" no forger (forger usa os 8 tipos direto; Decimal→Long/uuid→String(36) são
  convenções de autoria, não regra do serviço).

## 1.2 — 2026-06-20

- **OpenAPI** (3.1) por serviço: `forger/openapi.yaml`, `persistence-crs/openapi.yaml`,
  `persistence-q/openapi.yaml`, `br-service/openapi.yaml` (tech-agnóstico; só `Authorization`/`X-Tenant-Id`).
- **`05-antipatterns.md`**: o que mais quebra, por serviço (sintoma → causa → correção).
- `model-format.md`: identificação na projeção (linha por `aggregateid`; `status` = estado atual).
- Fronteira de publicação: a allowlist passa a incluir `.yaml`.
- `dataschema.md`: `status` documentado como **rótulo administrativo editável** (sem lifecycle imposto
  nem gate para criar entity). O ciclo "MODELING→RUNNING→STOPPED" da proposta **não** existe no código
  (drift do mirror); `ACTIVE` é status de broker, não de dataschema.

## 1.1 — 2026-06-20

- Guardião dividido: `docs/CLAUDE.md` (sensível, não publicado) + `public/CLAUDE-extended.md` (público).
- `llms.txt` como índice primário; `llms-full.txt` como fallback (cabeçalho + ordem alto-valor-primeiro).
- Regras contexto-aware (teto de tamanho, fatos-chave no topo, ordenação) no guardião.
- **Fronteira de publicação:** definida a allowlist do que é publicado e a denylist do que nunca sai,
  com as guardas de verificação antes de disponibilizar.

## 1.0 — 2026-06-20

Primeira versão consolidada da documentação pública para agentes de IA.

- Documentados os cinco serviços (forger, persistence-crs, es-n, persistence-q, br-service): guia,
  endpoints, erros e exemplos, com ciclo de vida de cada requisição.
- Documentos transversais: conceitos, composição, arquitetura ponta a ponta, fluxo de deploy,
  walkthrough único, autenticação/tenant, coordenação (CP-1…CP-7).
- **Gramática formal do `.model.json`** ([model-format.md](persistence-crs/spec/model-format.md)) +
  **JSON Schema** ([model.schema.json](persistence-crs/spec/model.schema.json)); os 6 modelos de
  exemplo validam contra o schema.
- Gramáticas **BNF** dos payloads do forger ([forger/bnfs/](forger/bnfs/README.md)).
- Índices: [`llms.txt`](llms.txt) (navegável) e [`llms-full.txt`](llms-full.txt) (corpus num arquivo).
- Sanitização **tech-agnóstica total**: sem nomes de produto/stack/versão, classes, filas, hosts,
  cabeçalhos internos, endpoints sem autenticação, UUIDs reais ou nomes de cliente.

> Para regenerar `llms-full.txt` após editar qualquer `.md`, concatene os arquivos na ordem do
> `llms.txt`.
