# adito — unidades

**Unidade** é um pedaço inteiro do documento que faz sentido sozinho: uma seção com o título dela, ou um registro
que se repete (um item de catálogo, uma ficha, um verbete). O trecho da busca é menor: serve para **achar**. A
unidade serve para **ler o todo** em volta do que foi achado, e para percorrer um documento item a item sem
pergunta nenhuma.

- Cada trecho da [busca](busca.md) traz `unidade: {id, titulo}`, ou `null` quando o trecho não está em nenhuma.
- Nem todo documento tem unidades: depende de o texto ter títulos de seção ou registros repetidos. O texto antes do
  primeiro título fica sem unidade.
- O `id` da unidade muda quando o conteúdo do documento é trocado. Não o guarde como referência duradoura: guarde o
  documento e peça as unidades de novo.

Credencial: `Authorization: Bearer <accessTokenEs256>` da conta de agente. Só aparecem unidades de documento
`ativo` da empresa da conta.

## Ler uma unidade

`GET /v1/unidades/{id}`

`200`:

| Campo | O quê |
|---|---|
| `id` | o identificador da unidade |
| `documento_id`, `documento_titulo` | o documento de origem |
| `titulo` | o título da unidade (o da seção, ou o do registro) |
| `trilha` | os títulos de seção acima dela |
| `ordem` | a posição da unidade no documento, a partir de 1 |
| `versao` | a versão do texto do documento de que a unidade saiu |
| `inicio`, `fim` | a posição da unidade no texto dessa versão |
| `etiquetas` | objeto `nome → valor` |
| `texto` | o texto inteiro da unidade |

`404` `unidade_desconhecida`: id inexistente, de outra empresa, de documento arquivado, ou de conteúdo já trocado.

Logo depois de uma troca de conteúdo, até o documento ser indexado de novo, as unidades ainda são as do texto
anterior, e a `versao` devolvida diz isso.

## Listar unidades

`GET /v1/unidades`

| Parâmetro | Obrigatório | O quê |
|---|---|---|
| `documento_id` | não | só as unidades desse documento |
| `filtro` | não | o mesmo objeto do [filtro da busca](busca.md#filtro-por-etiqueta), em JSON codificado em URL |
| `limite` | não | 1 a 200; sem ele, 50 |
| `cursor` | não | o `cursor` da página anterior, sem mudar |

Sem `documento_id` e sem `filtro`, lista todas as unidades da empresa. A ordem é por documento e, dentro dele, por
`ordem`.

`200`: `{"unidades": [{id, documento_id, titulo, trilha, ordem, inicio, fim, etiquetas}], "cursor": "<texto>" | null}`.
A lista não traz o `texto`: para ele, leia a unidade.

**Paginação:** enquanto `cursor` vier preenchido, repita a chamada com os **mesmos** `documento_id` e `filtro` e com
`cursor` igual ao recebido. `cursor: null` é a última página.

| Resposta | Quando |
|---|---|
| `200` com lista vazia | nada casa; ou o `documento_id` não existe, é de outra empresa ou está arquivado |
| `400` `requisicao_invalida` | `documento_id` que não é UUID; `limite` fora de 1 a 200; `cursor` alterado; parâmetro vazio |
| `400` `filtro_invalido` | `filtro` fora das regras |
| `503` `indisponivel` | o banco não respondeu; a empresa ainda não tem configuração de busca |

Estas rotas passam pelo limite por segundo da conta (`429` `taxa_excedida`) e não contam no uso do mês.
