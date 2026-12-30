# adito — documentos da conta de agente

A mesma conta que busca também cuida dos documentos **da empresa a que está ligada**. A empresa nunca vai no
caminho nem no corpo: sai da conta do token. Credencial: `Authorization: Bearer <accessTokenEs256>`.

| Rota | Faz |
|---|---|
| `POST /v1/documentos` | envia um documento |
| `GET /v1/documentos` | lista os documentos e o estado do preparo |
| `GET /v1/documentos/{documento}/texto` | o texto extraído |
| `PUT /v1/documentos/{documento}/conteudo` | troca o conteúdo, mantendo o id |
| `PATCH /v1/documentos/{documento}` | arquiva, reativa, troca as etiquetas |

**O que a conta de agente não faz:** apagar documento de vez, marcar como oficial, glossário e uso do mês. Isso é de
conta com papel, em [`/admin/v1`](documentos.md). A conta de agente que tenta apagar por lá recebe `403` `sem_papel`.

Documento de outra empresa não existe para a conta: `404` `documento_desconhecido`.

## Enviar

`POST /v1/documentos`

| Onde | Campo | Obrigatório | O quê |
|---|---|---|---|
| cabeçalho | `X-Nome-Arquivo` | sim | o nome do arquivo, codificado em URL. A extensão decide o tipo; o nome vira o título |
| cabeçalho | `X-Ref-Externa` | não | a identificação do documento no sistema de quem envia: 1 a 200 caracteres de `A-Z a-z 0-9 . _ : / -` |
| cabeçalho | `X-Etiquetas` | não | as etiquetas do documento: objeto JSON `nome → valor`, codificado em URL |
| corpo | — | sim | o arquivo cru, até 50 MB. Não é `multipart` |

Tipos aceitos: `pdf`, `docx`, `xlsx`, `csv`, `txt`, `md`. `csv`, `txt` e `md` têm de estar em UTF-8.

| Resposta | Quando | Corpo |
|---|---|---|
| `201` | documento criado | `{id, mime, ingestao: "na_fila", existente: false}` |
| `200` | a mesma `X-Ref-Externa` com o **mesmo conteúdo** já existe: nada é criado, e as etiquetas dele **não mudam** | `{id, mime, existente: true}` |
| `409` `ref_externa_em_uso` | a mesma `X-Ref-Externa` com **outro conteúdo** | use a troca de conteúdo |
| `400` `upload_recusado` | arquivo recusado; o campo `motivo` diz por quê ([erros](../erros.md#upload_recusado)) | |
| `400` `etiquetas_invalidas` | `X-Etiquetas` fora das regras abaixo | |

## Etiquetas

Etiqueta é um par `nome → valor` que quem envia põe no documento, para depois **filtrar** a busca e a lista de
unidades. O Adito guarda e compara; não interpreta.

| Regra | Valor |
|---|---|
| Pares por documento | até 20 |
| Nome | 1 a 40 caracteres de `a-z`, `0-9` e `_` |
| Valor | texto de 1 a 200 caracteres |
| Sem etiquetas | não mandar o cabeçalho; para limpar depois, `{"etiquetas": {}}` no `PATCH` |

No cabeçalho, o JSON vai codificado em URL: `{"curso":"ti"}` vira `%7B%22curso%22%3A%22ti%22%7D`.

Cada trecho e cada unidade do documento carrega as etiquetas dele. O corte do documento pode acrescentar outras; em
nome repetido, vale a do corte.

## Listar e acompanhar o preparo

`GET /v1/documentos` devolve a lista, do mudado por último para o mais antigo. Cada item:
`{id, titulo, mime, origem, ingestao, ingestao_motivo, estado, oficial, atualizado_em, etiquetas}`.
Os valores de `ingestao` estão em [documentos](documentos.md#acompanhar-o-preparo): o documento aparece na busca
quando chega a `indexado`.

`GET /v1/documentos/{documento}/texto` → `{versao, conversor, texto, paginas_sem_texto}`. As posições `inicio` e
`fim` de um trecho ou de uma unidade se referem a esse texto, na mesma `versao`.

## Trocar o conteúdo

`PUT /v1/documentos/{documento}/conteudo`, com o corpo e o `X-Nome-Arquivo` como no envio. O documento **mantém o
id** e as etiquetas. Resposta `200`: `{id, mime, trocado}`; `trocado` é `false` quando o conteúdo é o mesmo. A busca
segue respondendo com o texto antigo até o novo estar indexado. Só vale para documento `upload` e `ativo`; senão,
`409` `troca_recusada`.

## Arquivar, reativar, trocar etiquetas

`PATCH /v1/documentos/{documento}`, com `{"estado": "ativo"|"arquivado"}` e/ou `{"etiquetas": {…}}`.
Resposta: `{id, oficial, estado, etiquetas}`.

- O documento arquivado sai da busca e das unidades, e continua guardado; reativado, volta.
- `etiquetas` substitui o objeto **inteiro**, e vale na busca seguinte, sem reenviar o arquivo.
- `oficial` no corpo dá `400` `requisicao_invalida`; `empresa` ou `grupo`, `400` `empresa_no_corpo`.

## Limite e uso

Estas rotas passam pelo mesmo limite por segundo da conta e da empresa (`429` `taxa_excedida`, com `Retry-After`).
Com o banco fora, respondem `503` `indisponivel`. O limite de 50 MB vale também para envio sem `Content-Length`.
Elas **não contam** no uso do mês: só a busca conta.
