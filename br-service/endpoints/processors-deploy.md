# br-service · endpoints · implantar processadores

> Publica, remove e desfaz os **processadores de um project** de uma organização. O alvo vai na URL, e quem
> chama prova, com o token, que pode mexer nele. Guia: [../README.md](../README.md).

> ⚠️ Este endpoint publica **código que o serviço vai executar**. Quem consegue publicar num project
> passa a decidir o que roda nas regras de negócio dele. Trate as credenciais como tal.

## Contents
- As três operações
- Quem pode (cabeçalhos, papel e project)
- Publicar: o pacote, o que é recusado, a resposta
- Remover
- Desfazer
- Erros
- Saber se uma publicação valeu
- Exemplos

---

## As três operações

| Operação | Método · Path | Efeito |
|---|---|---|
| **publicar** | `POST /v3/brservice/processors/deploy/{org}/{project}` | acrescenta e atualiza. **Nunca remove** |
| **remover** | `DELETE /v3/brservice/processors/deploy/{org}/{project}/{rota}` | tira do ar **um** arquivo, o da URL |
| **desfazer** | `POST /v3/brservice/processors/rollback/{org}/{project}/{backupId}` | repõe o project como estava antes de um ato |

Cada operação mexe **só naquele project**. Os outros projects da organização, e os de outras organizações, não são
tocados: dois publicadores podem dividir uma organização sem um apagar o trabalho do outro.

> ⛔ **Não há publicação por organização.** As URLs sem o `{project}`, que trocavam a árvore inteira da organização, foram
> removidas (CHANGELOG 1.155). Quem as chamava passa a fazer um pedido por project.

### Variáveis de caminho

| Variável | Formato | O que é |
|---|---|---|
| `{org}` | minúsculas, dígitos, `-` e `_`; começa por letra ou dígito; até 64 caracteres | a organização, **primeiro segmento da rota** |
| `{project}` | só letras minúsculas, até 16 | o nome do [project](../../forger/endpoints/project.md), **segundo segmento da rota**. Aceita também `_shared` |
| `{rota}` | o caminho dentro do project, com barras | só no remover |
| `{backupId}` | o valor devolvido por um ato anterior | só no desfazer |

**`_shared`** é o apoio comum aos projects de uma organização, na raiz dela. É publicado como um alvo próprio,
`…/deploy/{org}/_shared`.

## Quem pode

### Cabeçalhos — os três são obrigatórios

| Cabeçalho | Valor | Papel |
|---|---|---|
| `X-Processors-Deploy-Credential` | UUID, entregue no provisionamento | autoriza a **operação**: é a credencial do serviço |
| `Authorization` | `Bearer <token de acesso>` | diz **quem** chama e o **papel** dele em cada organização |
| `X-Forger-Credential` | UUID, entregue no provisionamento | exigido pela **borda**, antes de o pedido chegar ao serviço |

> ⛔ **Nunca envie `X-Tenant-Id` junto com `X-Forger-Credential`.** A borda recusa os dois juntos com `400` e
> `tipo: multiple_headers`. Nesta rota vai **só** o `X-Forger-Credential`.

O token é o `accessToken` do login da plataforma ([autenticação](../../06-autenticacao.md)). A assinatura é verificada:
token forjado, expirado ou com algoritmo trocado é recusado.

### Papel e project

As credenciais não bastam. O serviço confere, nesta ordem:

1. o portador do token é **`API_MASTER` ou `API_ENGINEER` na `{org}` da URL**, senão `403`. Papel em outra organização
   não vale;
2. o `{project}` **existe naquela organização**, senão `403`. O `_shared` não passa por esta conferência.

Se não for possível conferir o project, a resposta é `503` e **nada é publicado**.

### O project `protocolo` é da plataforma

Em toda organização, o project **`protocolo`** guarda as regras da própria plataforma. Elas só mudam pelo painel dela, e
cada mudança é aprovada com a passkey de um `API_MASTER` da organização. Um pedido sem essa aprovação recebe `403`,
`tipo: AprovacaoNecessaria`; nada muda, e a tentativa fica no [log](logs.md#atos-de-implantação). Não dê esse nome a um
project do seu aplicativo.

## Publicar

### Corpo

O **arquivo compactado cru**, com `Content-Type: application/zip`. Não é formulário nem `multipart`. Tamanho máximo:
**5 MB**.

> **O `413` não vem deste serviço, e não vem em JSON.** Pacote acima do teto é barrado na borda, e a resposta é uma
> **página HTML**. Trate `413` pelo código, não pelo corpo.

### Formato do pacote

**Uma regra só:** o caminho de cada arquivo dentro do pacote é o que vem **depois da organização** na rota, e começa
pelo project da URL.

| No pacote | Publicado em | Responde por |
|---|---|---|
| `vendas/vendas/pedido/criar…` | `…/deploy/acme/vendas` | `acme/vendas/vendas/pedido/criar` |

O primeiro `vendas` é o project, e o segundo é o bounded context: por convenção os dois têm o mesmo nome, e os dois vão
no caminho.

Monte-o de dentro da pasta da organização, com a pasta do project:

```
cd acme && zip -r ../vendas.zip vendas
```

Arquivo fora do project recusa o pacote **inteiro**, com `400` e a lista em `arquivos`. Isso inclui o pacote embrulhado
na pasta da organização (`acme/vendas/…`).

Extensões aceitas: arquivos de processador e `.json` (dados de apoio).

### O que não veio no pacote continua no ar

Publicar **não remove**. O pacote pode trazer só os arquivos que mudaram: o resto do project continua como está, e a
resposta o lista em `foraDoPacote`. Para tirar um arquivo, use o [remover](#remover).

> **Renomear são dois pedidos:** publique o nome novo e remova o antigo. Só publicar deixa os dois no ar.

### A trava: nada some sem pedido

Se a mudança fizesse sumir do ar uma rota que ninguém pediu para tirar, ela é **desfeita na hora** e a resposta é `409`,
com as rotas em `rotas`. Nenhuma chamada chega a ver o estado ruim. Os dois casos típicos:

- a versão nova de um processador **não carrega**: importa algo que não existe, ou lança no topo do arquivo. O motivo vem
  em `motivos`, e a versão antiga continua respondendo;
- a mudança tira ou quebra um **arquivo de apoio** de que outro processador depende ao ser carregado, mesmo que de outro
  project.

A trava confere se o processador **carrega**, não se ele **acerta**: erro que só aparece ao executar não é pego aqui.

### O que é recusado

O pacote inteiro é validado antes de qualquer coisa ser gravada. Falhou uma entrada, **nada** é publicado.

| Recusa | Por quê |
|---|---|
| Arquivo fora do `{project}` da URL | alcançaria o que não é do project |
| Entrada com `..`, caminho absoluto ou link simbólico | escaparia da pasta |
| Extensão não aceita | só processador e `.json` entram |
| **Erro de sintaxe** | cada arquivo é **compilado**, sem executar, antes de entrar |
| Mais de **500 entradas**, arquivo acima de **1 MB** ou total acima de **20 MB**, descompactados | defesa contra pacote-bomba |
| Arquivo maior do que o próprio pacote declara, ou dois com o mesmo destino | pacote adulterado ou ambíguo |
| Arquivo compactado ilegível, corpo vazio | — |

### Resposta

`200`:

```json
{
  "org": "acme",
  "project": "vendas",
  "backupId": "<id para desfazer, ou null se nada mudou>",
  "adicionados": ["vendas/vendas/cliente/criar…"],
  "atualizados": ["vendas/vendas/pedido/criar…"],
  "removidos": [],
  "foraDoPacote": ["vendas/vendas/pedido/cancelar…"],
  "arquivos": ["vendas/vendas/cliente/criar…", "vendas/vendas/pedido/criar…"],
  "rotas": ["acme/vendas/vendas/cliente/criar", "acme/vendas/vendas/pedido/criar"],
  "recarga": {
    "total": 12,
    "totalPublicaveis": 8,
    "adicionadas": ["acme/vendas/vendas/cliente/criar"],
    "removidas": [],
    "descartados": [],
    "diretoriosIlegiveis": []
  }
}
```

> Ilustrativo — `<...>` é placeholder, não JSON literal.

| Campo | O que é |
|---|---|
| `backupId` | **guarde-o**: é o que permite desfazer. `null` quando o pacote era igual ao que já estava no ar |
| `adicionados` · `atualizados` | os arquivos novos, e os que mudaram de conteúdo |
| `removidos` | sempre vazio ao publicar; preenchido ao remover e ao desfazer |
| `foraDoPacote` | o que já estava no project, não veio no pacote e **continua no ar** |
| `arquivos` · `rotas` | o que o pacote trouxe. Dizem o que foi **enviado**, não o que foi carregado |
| `recarga.total` | quantas rotas o serviço atende agora, contando as internas dele. `totalPublicaveis` conta só as publicadas |
| `recarga.adicionadas` · `removidas` | as rotas que passaram a existir e as que deixaram. Atualizar uma rota que já existia **não** aparece aqui |
| `recarga.descartados` | arquivos que **não viraram rota**, de todo o serviço, com o motivo |

**As rotas entram em vigor na hora**, sem reinício.

**Processador novo que não virou rota** responde `200`, porque nada saiu do ar. Ele está em `rotas`, não está em
`recarga.adicionadas`, e o motivo está em `recarga.descartados`. Arquivo de apoio também aparece em `descartados`, com
"não exporta função", e nele isso é o esperado.

Cada item de `descartados` tem dois campos, e os itens de `motivos`, no `409`, têm a mesma forma:

```json
[
  { "rota": "acme/vendas/vendas/_shared/apoio", "motivo": "nao exporta funcao" },
  { "rota": "acme/vendas/vendas/pedido/criar", "motivo": "falhou ao carregar: Cannot find module '../nao-existe'" }
]
```

- `rota` começa pela organização e não tem extensão, como em `rotas`. Arquivo `.json` nunca aparece;
- `motivo` é `nao exporta funcao` ou começa por `falhou ao carregar: `, seguido da primeira linha do erro.

A lista é de **todo o serviço**. Para saber se a sua publicação tem processador que não carregou, cruze-a com as `rotas` da
resposta. O que estiver nas duas com `falhou ao carregar` é defeito; com `nao exporta funcao`, só é esperado em arquivo de
apoio.

> **Como evitar.** Deixe o topo do arquivo sem trabalho: só declarações e importações do que existe no ambiente. Tudo que
> possa falhar vai **dentro** da função exportada, onde a falha vira um `400` visível na chamada.

## Remover

```
DELETE /v3/brservice/processors/deploy/{org}/{project}/{rota}
```

Tira **um** arquivo por pedido. `{rota}` é o caminho dentro do project: para tirar
`acme/vendas/vendas/pedido/cancelar`, é `vendas/pedido/cancelar`. Arquivo de dados vai com a extensão,
`…/vendas/campos.json`. Não há remoção de um project inteiro.

`200` com `org`, `project`, `backupId`, `removidos` e `recarga`. Uma remoção também se desfaz.

- arquivo que não existe → `404`;
- arquivo de que outro processador depende para carregar → `409`, e nada sai.

## Desfazer

```
POST /v3/brservice/processors/rollback/{org}/{project}/{backupId}
```

Repõe o project como estava antes do ato identificado por `{backupId}`: uma publicação, uma remoção ou outro desfazer.
Os demais projects não mudam. `200` com a mesma forma, mais `desfeito`, o id do ato desfeito. O `backupId` da resposta é
novo, e serve para voltar atrás.

| Situação | Resposta |
|---|---|
| o project **mudou depois** daquele ato | `409` `MudouDepois`, com o id da mudança mais recente em `ultimaMudanca`. Desfaça da mais nova para a mais antiga. Isso inclui repetir um desfazer que já valeu |
| o id não existe, ou já expirou: os backups são podados por idade | `404` |
| o backup perdeu arquivos na poda | `409` `BackupIncompleto` |
| o id é de outra organização ou de outro project | `400` |
| o id é de antes desta versão, quando o backup era da organização inteira | `409` `BackupDaOrganizacao` |

Em todos eles, nada é alterado.

## Erros

Corpo: `{ status, mensagem, tipo }`, com a lista indicada quando houver. Catálogo geral: [../erros.md](../erros.md).

| Código | `tipo` | Quando |
|---|---|---|
| `400` | `ForaDoProject` | o pacote traz arquivo fora do project: lista em `arquivos` |
| `400` | `ErroDeploy` | pacote, nome ou caminho inválido |
| `400` **da borda** | `multiple_headers` | `X-Tenant-Id` enviado junto com `X-Forger-Credential` |
| `401` **da borda** | `missing_forger_credential` | `X-Forger-Credential` ausente: o pedido não chega ao serviço |
| `401` | `NaoAutorizado` | credencial do serviço ausente ou incorreta, ou token ausente, expirado ou inválido |
| `403` | `Proibido` | sem o papel na organização da URL, ou o project não é dela |
| `403` | `AprovacaoNecessaria` | o project é da plataforma, e falta a aprovação por passkey, ou ela não vale: ver [o project `protocolo`](#o-project-protocolo-é-da-plataforma) |
| `409` | `SemQuemAprove` | a mudança deixaria o `protocolo` sem nenhum `API_MASTER` que aprove a seguinte |
| `404` | `NaoEncontrado` | o arquivo a remover, ou o backup, não existe |
| `409` | `RotasSumiriam` | a mudança tiraria do ar rota que ninguém pediu para tirar: listas em `rotas` e `motivos`. **Já foi desfeita** |
| `409` | `MudouDepois` · `BackupIncompleto` · `BackupDaOrganizacao` | ver [desfazer](#desfazer) |
| `500` | — | falha ao gravar ou trocar. A mudança não vale |
| `503` | `ConferenciaIndisponivel` | não foi possível conferir o project. Tente de novo |
| `503` | `ConfiguracaoAusente` | implantação não provisionada neste ambiente |

## Saber se uma publicação valeu

A resposta pode se perder no caminho, por exemplo num `408` da borda, com a publicação já feita. Duas formas de saber:

- **repita o mesmo pedido.** É seguro: se já tinha valido, a resposta vem com `adicionados` e `atualizados` vazios e
  `backupId: null`;
- **consulte o [log](logs.md#atos-de-implantação).** Toda publicação, remoção e desfazer fica registrada, com quem pediu,
  o que entrou, o que saiu e o `backupId`. As recusas também.

## Exemplos

Publicar:

```
curl -X POST \
  -H 'X-Processors-Deploy-Credential: <uuid>' \
  -H 'X-Forger-Credential: <uuid>' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/zip' \
  --data-binary @vendas.zip \
  https://<base>/v3/brservice/processors/deploy/acme/vendas
```

Remover uma rota:

```
DELETE /v3/brservice/processors/deploy/acme/vendas/vendas/pedido/cancelar
X-Processors-Deploy-Credential: <uuid>
X-Forger-Credential: <uuid>
Authorization: Bearer <token>
```

Desfazer:

```
POST /v3/brservice/processors/rollback/acme/vendas/<backupId>
X-Processors-Deploy-Credential: <uuid>
X-Forger-Credential: <uuid>
Authorization: Bearer <token>
```

Depois de publicar, confirme pela [consulta de log](logs.md) que as execuções da rota nova estão saindo com
`outcome: success`.
