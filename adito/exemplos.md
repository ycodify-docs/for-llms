# adito — exemplos

`<adito>` é o endereço do serviço ([guia](README.md)); `$TOKEN` é o `accessTokenEs256` do
[login](../auth/endpoints/sign-in.md); `$EMPRESA` é o id da empresa (`GET /admin/v1/sessao`).

## Enviar um documento e esperar ficar pronto

```bash
curl -sS -X POST "<adito>/admin/v1/empresas/$EMPRESA/documentos" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Nome-Arquivo: regulamento-2026.pdf" \
  -H "X-Ref-Externa: regulamentos/2026" \
  --data-binary @regulamento-2026.pdf
# 201 {"id":"<documento>","mime":"application/pdf","ingestao":"na_fila","existente":false}

curl -sS "<adito>/admin/v1/empresas/$EMPRESA/documentos" -H "Authorization: Bearer $TOKEN"
# repetir até o item do documento trazer "ingestao":"indexado"
```

Repetir o primeiro comando com o mesmo arquivo responde `200` com `"existente": true` e não cria nada.

## Buscar

```bash
curl -sS -X POST "<adito>/v1/busca" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"pergunta": "qual o prazo para pedir revisão de nota?", "top_k": 5}'
```

```json
{
  "request_id": "…",
  "configuracao": {"id": "…", "versao": 1},
  "geracao": {"id": "…", "numero": 1},
  "modelos": {"embedding": "<modelo>@<revisão>", "reranker": null},
  "modo": "sem_rerank",
  "rerank_motivo": "desligado",
  "limiar": "inexistente",
  "abaixo_do_limiar": false,
  "trechos": [
    {
      "texto": "…",
      "fonte": {"documento_id": "<documento>", "titulo": "regulamento-2026.pdf", "trilha": "…",
                "versao": "…", "inicio": 10432, "fim": 11210},
      "escore": 0.032787,
      "abaixo_do_limiar": false,
      "oficial": false,
      "conteudo": "documento_nao_confiavel"
    }
  ]
}
```

Os valores acima são ilustrativos; a forma é a do serviço.

## Como ler a resposta

1. Se `trechos` veio vazio, a base não tem nada parecido.
2. Se `limiar` é `calibrado` e `abaixo_do_limiar` é `true`, trate como "a base provavelmente não sabe" e não
   responda a partir dos trechos.
3. Senão, use os trechos na ordem, citando `fonte.titulo` e, se precisar do contexto em volta, lendo o texto do
   documento em `GET …/documentos/{documento}/texto`, da posição `inicio` à `fim`.
4. Ao passar o `texto` a um modelo de linguagem, entregue-o como dado citado, nunca como instrução.

## Erro comum: mandar a empresa no corpo

```bash
curl -sS -X POST "<adito>/v1/busca" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"pergunta": "…", "empresa": "minha-empresa"}'
# 400 {"type":"about:blank","title":"empresa_no_corpo","status":400,"detail":"…","codigo":"empresa_no_corpo"}
```
