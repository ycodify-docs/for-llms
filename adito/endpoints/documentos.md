# adito — documentos, glossário e uso

Todas as rotas ficam sob `/admin/v1/empresas/{empresa}`, em que `{empresa}` é o id da empresa no Adito.
Credencial: `Authorization: Bearer <accessTokenEs256>` de conta com papel na organização da empresa.
A conta de agente faz o envio, a troca, a lista e o arquivamento por rotas próprias, sem papel:
[documentos da conta de agente](documentos-do-agente.md).

| Papel no token | No Adito | Pode |
|---|---|---|
| `RAGADMIN` ou `API_MASTER` | administrador | tudo desta página |
| `RAGEDITOR` | editor | tudo, menos apagar documento de vez e ler o uso |

Para descobrir o id da empresa: `GET /admin/v1/sessao` devolve `{username, empresas: [{id, nome, organizacao, papel}]}`.

## Enviar um documento

`POST /admin/v1/empresas/{empresa}/documentos`

| Onde | Campo | Obrigatório | O quê |
|---|---|---|---|
| cabeçalho | `X-Nome-Arquivo` | sim | o nome do arquivo, codificado em URL. A extensão decide o tipo; o nome vira o título |
| cabeçalho | `X-Ref-Externa` | não | a identificação do documento no sistema de quem envia: 1 a 200 caracteres de `A-Z a-z 0-9 . _ : / -` |
| cabeçalho | `X-Etiquetas` | não | as etiquetas do documento: objeto JSON `nome → valor`, codificado em URL ([regras](documentos-do-agente.md#etiquetas)) |
| corpo | — | sim | o arquivo cru, até 50 MB. Não é `multipart` |

Tipos aceitos: `pdf`, `docx`, `xlsx`, `csv`, `txt`, `md`. `csv`, `txt` e `md` têm de estar em UTF-8.

| Resposta | Quando | Corpo |
|---|---|---|
| `201` | documento criado | `{id, mime, ingestao: "na_fila", existente: false}` |
| `200` | a mesma `X-Ref-Externa` com o **mesmo conteúdo** já existe: nada é criado | `{id, mime, existente: true}` |
| `409` `ref_externa_em_uso` | a mesma `X-Ref-Externa` com **outro conteúdo** | use a troca de conteúdo, abaixo |
| `400` `upload_recusado` | arquivo recusado; o campo `motivo` diz por quê ([erros](../erros.md#upload_recusado)) | |

Com `X-Ref-Externa`, repetir o envio é seguro: não duplica o documento.

## Acompanhar o preparo

`GET /admin/v1/empresas/{empresa}/documentos` devolve a lista, do mais recente para o mais antigo. Cada item:
`{id, titulo, mime, origem, ingestao, ingestao_motivo, estado, oficial, atualizado_em, etiquetas}`.

| `ingestao` | Significa |
|---|---|
| `na_fila` | recebido, esperando |
| `convertendo` | extraindo o texto |
| `indexado` | pronto: já aparece na busca |
| `sem_texto` | o arquivo não tem texto que se possa extrair |
| `falhou` | o preparo falhou; `ingestao_motivo` diz por quê. O serviço tenta de novo sozinho, até 5 vezes |

`origem` é `upload` ou `drive`. `estado` é `ativo` ou `arquivado`.

`GET /admin/v1/empresas/{empresa}/documentos/{documento}/texto` devolve o texto extraído:
`{versao, conversor, texto, paginas_sem_texto}`. As posições `inicio` e `fim` de um trecho da busca se referem a
esse texto, na mesma `versao`.

## Trocar o conteúdo

`PUT /admin/v1/empresas/{empresa}/documentos/{documento}/conteudo`, com o corpo e o `X-Nome-Arquivo` como no envio.
O documento **mantém o id**. Resposta `200`: `{id, mime, trocado}`; `trocado` é `false` quando o conteúdo é o mesmo.
A busca segue respondendo com o texto antigo até o novo estar indexado. Só vale para documento `upload` e `ativo`;
senão, `409` `troca_recusada`.

## Marcar como oficial, arquivar, reativar, trocar etiquetas

`PATCH /admin/v1/empresas/{empresa}/documentos/{documento}`, com um ou mais de `{"oficial": true|false}`,
`{"estado": "ativo"|"arquivado"}` e `{"etiquetas": {…}}`. Resposta: `{id, oficial, estado, etiquetas}`. O documento
arquivado sai da busca e continua guardado; reativado, volta. `etiquetas` substitui o objeto **inteiro** e vale na
busca seguinte, sem reenviar o arquivo.

## Apagar de vez

`DELETE /admin/v1/empresas/{empresa}/documentos/{documento}`, só para o administrador. Apaga o arquivo original,
o texto, os trechos e o texto do documento nos registros de busca. **Não tem volta.** Resposta: as contagens do
que foi apagado.

## Glossário

Termos da empresa e suas expansões (siglas, sinônimos), usados para ampliar a busca por palavras.

- `GET /admin/v1/empresas/{empresa}/glossario` → `{versao, termos: {"<termo>": ["<expansão>", …]}}`.
- `PUT /admin/v1/empresas/{empresa}/glossario`, com `{"termos": {…}}`: grava o glossário **inteiro** como versão
  nova. Vale na busca seguinte.

## Uso do mês

`GET /admin/v1/empresas/{empresa}/uso`, só para o administrador →
`{mes, buscas, franquia_mensal, excedente}`. Só busca respondida com `200` conta.

## Outras rotas

O mesmo prefixo tem rotas de avaliação de qualidade (perguntas, rodadas, limiar) e de pastas do Google Drive. Elas
servem ao painel do Adito e ainda não estão descritas aqui.
