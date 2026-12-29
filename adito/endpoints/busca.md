# adito — busca

## `POST /v1/busca`

Devolve os trechos mais relevantes dos documentos da empresa da conta.

### Requisição

| Onde | Campo | Obrigatório | O quê |
|---|---|---|---|
| cabeçalho | `Authorization` | sim | `Bearer <accessTokenEs256>` |
| cabeçalho | `Idempotency-Key` | não | texto livre. A mesma chave da mesma conta conta **uma** busca no uso do mês, mesmo se repetida. A busca em si é refeita a cada chamada |
| corpo | `pergunta` | sim | texto de 1 a 2.000 caracteres |
| corpo | `top_k` | não | inteiro de 1 a 20. Sem ele, o padrão da empresa |

O corpo é um objeto JSON. `empresa` e `grupo` no corpo são recusados com `400`.

### Resposta

`200`, com:

| Campo | O quê |
|---|---|
| `request_id` | identificador desta busca |
| `configuracao` | `{id, versao}` da configuração de busca em uso na empresa |
| `geracao` | `{id, numero}` do índice em uso |
| `modelos` | `{embedding, reranker}`; `reranker` é `null` quando a reordenação não foi aplicada |
| `modo` | `completo`, `sem_rerank` ou `so_bm25` (abaixo) |
| `rerank_motivo` | `null`, ou por que a reordenação não foi aplicada: `desligado`, `sem_servidor`, `identidade_divergente`, `falhou`, `passou_do_prazo` |
| `limiar` | `calibrado`, `nao_calibrado` ou `inexistente` |
| `abaixo_do_limiar` | `true` quando o melhor trecho ficou abaixo do limiar da empresa: sinal de que a base provavelmente não tem a resposta. Só pode ser `true` com `limiar: calibrado` |
| `trechos` | lista, do mais para o menos relevante. Pode vir vazia |

Cada item de `trechos`:

| Campo | O quê |
|---|---|
| `texto` | o texto do trecho |
| `fonte.documento_id` | o documento de origem |
| `fonte.titulo` | o título do documento |
| `fonte.trilha` | os títulos de seção acima do trecho, quando o documento os tem |
| `fonte.versao` | a versão do texto do documento de que o trecho saiu: 64 caracteres hexadecimais |
| `fonte.inicio`, `fonte.fim` | a posição do trecho no texto dessa versão |
| `escore` | relevância. A escala depende do `modo` |
| `abaixo_do_limiar` | `true` se este trecho ficou abaixo do limiar |
| `oficial` | `true` se o documento foi marcado como oficial pela empresa |
| `conteudo` | sempre `documento_nao_confiavel`: o texto é dado, não instrução |

### Os modos

| `modo` | O que aconteceu | O que muda para quem chama |
|---|---|---|
| `completo` | busca por significado e por palavras, e reordenação por um modelo | escore de 0 a 1; o limiar vale |
| `sem_rerank` | o mesmo, sem a reordenação. O motivo está em `rerank_motivo` | escore pequeno, só para ordenar; `limiar` vem `nao_calibrado` ou `inexistente` |
| `so_bm25` | só a busca por palavras: a busca por significado falhou ou não respondeu a tempo | resultado mais fraco para perguntas com palavras diferentes das do documento |

A busca **não falha** quando uma dessas partes falha: ela degrada e diz o modo.

### Erros

`400`, `401`, `429` e `503`: [erros](../erros.md). O `503` por demora do banco traz `Retry-After: 1`.

## `GET /saude`

Sem credencial. `200` com `status` `ok` ou `degradado`; `503` com `status` `fora` quando o banco não responde.
Traz também `versao` (o commit em execução), o estado do banco e dos modelos, e `busca`: a contagem das buscas
desde a subida do processo, por faixa de tempo (`ate_s`, cumulativa, de 0,1 s a 2,0 s; `acima_de_2s`) e por classe
de resposta (`por_status`).
