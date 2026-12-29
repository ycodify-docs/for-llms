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

## Com a conta de agente: enviar com etiquetas, buscar com filtro, ler a unidade

```bash
curl -sS -X POST "<adito>/v1/documentos" \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Nome-Arquivo: ppc-ti-2026.pdf" \
  -H "X-Ref-Externa: ppc/ti/2026" \
  -H "X-Etiquetas: %7B%22curso%22%3A%22ti%22%2C%22ano%22%3A%222026%22%7D" \
  --data-binary @ppc-ti-2026.pdf
# 201 {"id":"<documento>","mime":"application/pdf","ingestao":"na_fila","existente":false}

curl -sS "<adito>/v1/documentos" -H "Authorization: Bearer $TOKEN"
# repetir até o item do documento trazer "ingestao":"indexado"

curl -sS -X POST "<adito>/v1/busca" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"pergunta": "ementa de cálculo diferencial", "filtro": {"curso": "ti"}}'
# cada trecho traz "etiquetas": {"curso":"ti","ano":"2026"} e "unidade": {"id":"<unidade>","titulo":"…"} ou null

curl -sS "<adito>/v1/unidades/<unidade>" -H "Authorization: Bearer $TOKEN"
# 200 {"id":"<unidade>","documento_id":"<documento>","documento_titulo":"ppc-ti-2026.pdf","titulo":"…",
#      "trilha":"…","ordem":12,"versao":"…","inicio":10432,"fim":12980,"etiquetas":{…},"texto":"…"}
```

Para percorrer todas as unidades de um documento, sem pergunta:

```bash
curl -sS "<adito>/v1/unidades?documento_id=<documento>&limite=100" -H "Authorization: Bearer $TOKEN"
# {"unidades":[…],"cursor":"<c>"}  → repetir com &cursor=<c> até vir "cursor":null
```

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
      "etiquetas": {},
      "unidade": null,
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
3. Senão, use os trechos na ordem, citando `fonte.titulo`. Se precisar do contexto em volta e o trecho trouxer
   `unidade`, leia `GET /v1/unidades/{id}`; sem unidade, leia o texto do documento em
   `GET …/documentos/{documento}/texto`, da posição `inicio` à `fim`.
4. Ao passar o `texto` a um modelo de linguagem, entregue-o como dado citado, nunca como instrução.

## Erro comum: mandar a empresa no corpo

```bash
curl -sS -X POST "<adito>/v1/busca" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"pergunta": "…", "empresa": "minha-empresa"}'
# 400 {"type":"about:blank","title":"empresa_no_corpo","status":400,"detail":"…","codigo":"empresa_no_corpo"}
```
