# adito — erros

Todo erro do Adito vem em `application/problem+json`:

```json
{"type": "about:blank", "title": "<codigo>", "status": 400, "detail": "<motivo legível>", "codigo": "<codigo>"}
```

**Decida pelo `codigo`**, que é estável. O `detail` é para leitura humana e pode mudar.

## Na busca (`POST /v1/busca`) e nas unidades (`/v1/unidades`)

| HTTP | `codigo` | Quando | O que fazer |
|---|---|---|---|
| 400 | `requisicao_invalida` | corpo ausente, que não é JSON ou que não é objeto JSON; `pergunta` vazia ou acima de 2.000 caracteres; `top_k` fora de 1 a 20 | corrigir a requisição |
| 400 | `empresa_no_corpo` | o corpo traz `empresa` ou `grupo` | tirar: a empresa sai da conta |
| 400 | `filtro_invalido` | `filtro` fora das regras ([busca](endpoints/busca.md#filtro-por-etiqueta)) | corrigir o filtro |
| 404 | `unidade_desconhecida` | unidade inexistente, de outra empresa, de documento arquivado ou de conteúdo já trocado | pedir as unidades do documento de novo |
| 401 | `credencial_invalida` | falta o `Authorization: Bearer`; token recusado (expirado, assinatura, emissor); conta não ligada a empresa; conta revogada; conta fora da organização da empresa | refazer o login e usar o `accessTokenEs256`; se persistir, falar com o operador |
| 429 | `taxa_excedida` | passou do limite de chamadas por segundo da conta ou da empresa (vale para todas as rotas `/v1`) | esperar os segundos do cabeçalho `Retry-After` |
| 503 | `indisponivel` | o banco não respondeu ou passou do prazo; a empresa ainda não tem configuração de busca | tentar de novo; com `Retry-After`, depois desse tempo |

## Nos documentos (`/v1/documentos` e `/admin/v1/…`)

Nas rotas `/v1/documentos`, valem também o `401` e o `429` da tabela acima; `403` e `empresa_desconhecida` são só do
`/admin/v1`.

| HTTP | `codigo` | Quando |
|---|---|---|
| 400 | `requisicao_invalida` | corpo fora do formato da rota |
| 400 | `upload_recusado` | arquivo recusado; ver abaixo |
| 400 | `etiquetas_invalidas` | etiquetas fora das regras ([etiquetas](endpoints/documentos-do-agente.md#etiquetas)) |
| 401 | `credencial_invalida` · `conta_revogada` | token ausente ou recusado · conta revogada pelo operador |
| 403 | `sem_papel` | a conta não tem papel do Adito na organização, ou a rota é só do administrador |
| 404 | `empresa_desconhecida` | empresa inexistente **ou** de outra organização. Os dois casos são indistinguíveis de propósito |
| 404 | `documento_desconhecido` | documento inexistente, de outra empresa, ou ainda sem texto extraído |
| 409 | `ref_externa_em_uso` | a `X-Ref-Externa` já é de um documento com outro conteúdo |
| 503 | `indisponivel` | o banco não respondeu; tentar de novo |
| 409 | `troca_recusada` | troca de conteúdo em documento que não é `upload` (`motivo: origem`) ou está arquivado (`motivo: arquivado`) |

### `upload_recusado`

O corpo do erro traz também `motivo`:

| `motivo` | Quando |
|---|---|
| `nome` | nome do arquivo vazio, com mais de 255 caracteres ou com caractere de controle |
| `extensao` | extensão fora de `pdf`, `docx`, `xlsx`, `csv`, `txt`, `md` |
| `tamanho` | arquivo vazio ou acima de 50 MB |
| `assinatura` | o conteúdo não é do tipo que a extensão diz |
| `compactacao` | `docx` ou `xlsx` que se expande demais ao abrir |
| `macro` | `docx` ou `xlsx` com macro |
| `texto` | `csv`, `txt` ou `md` com byte nulo ou fora de UTF-8 |
| `ref_externa` | `X-Ref-Externa` fora do formato |
