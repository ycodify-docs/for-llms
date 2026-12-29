# adito — busca em documentos da empresa (guia)

> **Papel:** o Adito guarda os documentos de uma empresa e responde a perguntas com os **trechos** mais
> relevantes deles, cada um com a fonte. Ele **não redige resposta**: entrega os trechos, e quem chama decide o
> que fazer com eles. No código e nos repositórios o serviço se chama `rag-engine`.
> Pré-requisitos: [autenticação](../06-autenticacao.md) e [login — token ES256](../auth/endpoints/sign-in.md#token-es256-e-chave-pública-jwks).

> **Estado em 2026-12-29:** o serviço ainda **não está publicado** em endereço da plataforma. Este guia descreve
> a interface como está no código (`rag-engine`, ramo `feature/primeira-versao`, `68bf4b1`). O endereço entra
> aqui quando a infra publicar o serviço; até lá, `<adito>` nos exemplos é o endereço que o operador informar.

## O que o serviço faz

1. **Recebe documentos** de uma empresa: por envio de arquivo ou por uma pasta do Google Drive cadastrada.
2. **Prepara** cada documento: extrai o texto, corta em trechos e indexa. Isso leva de segundos a minutos, e o
   estado de cada documento pode ser consultado.
3. **Busca:** dada uma pergunta, devolve até 20 trechos, do mais para o menos relevante, com o documento de
   origem, a posição no texto e um escore. A busca pode ser **filtrada por etiqueta**.
4. **Entrega a unidade inteira:** a seção ou o registro em volta de um trecho, e a lista das unidades de um
   documento, sem pergunta ([unidades](endpoints/unidades.md)).

## Etiquetas, trechos e unidades

- **Etiqueta** é um par `nome → valor` que quem envia põe no documento (`curso: ti`, `ano: 2026`). Serve para
  filtrar. O serviço não sabe o que ela quer dizer.
- **Trecho** é o pedaço pequeno que a busca devolve.
- **Unidade** é o pedaço inteiro em que o trecho está: uma seção, ou um registro que se repete.

O uso típico: buscar com filtro, e para cada trecho que interessa ler a unidade dele.

## Quem chama o quê

| Quem | Rotas | Como se identifica |
|---|---|---|
| **Conta de agente** (um serviço ou agente que consulta) | [`POST /v1/busca`](endpoints/busca.md) · [`/v1/documentos…`](endpoints/documentos-do-agente.md) · [`/v1/unidades…`](endpoints/unidades.md) | `Authorization: Bearer <accessTokenEs256>` de uma conta **ligada a uma empresa** pelo operador |
| **Pessoa ou serviço que administra o acervo** (apagar de vez, oficial, glossário, uso) | [`/admin/v1/empresas/{empresa}/…`](endpoints/documentos.md) | o mesmo tipo de token, de conta com papel `RAGADMIN`, `RAGEDITOR` ou `API_MASTER` na organização da empresa |
| Qualquer um | `GET /saude` | sem credencial |

## Empresa, organização e isolamento

- Uma **organização** da plataforma pode ter várias **empresas** no Adito. Cada empresa tem os próprios
  documentos, glossário e configuração, e uma não enxerga a outra.
- **Na busca, a empresa nunca vai no corpo.** Ela sai da conta do token: cada conta de agente é ligada a **uma**
  empresa. Mandar `empresa` ou `grupo` no corpo dá `400` ([erros](erros.md)).
- **Na administração, a empresa vai no caminho**, e só é aceita se for de uma organização presente no token.
  Empresa de outra organização responde `404`, igual a empresa inexistente.

## Como começar a usar

1. O operador do Adito cria a empresa e **liga** a conta de agente a ela. Não há rota para isso: é um ato de
   operação, pedido a quem opera o serviço.
2. A conta faz o login no `auth` e usa o campo **`accessTokenEs256`** da resposta
   ([sign-in](../auth/endpoints/sign-in.md)). O `accessToken` comum não é aceito.
3. Envia os documentos, com as etiquetas que quiser ([documentos da conta de agente](endpoints/documentos-do-agente.md)),
   e acompanha o campo `ingestao` até `indexado`.
4. Busca ([busca](endpoints/busca.md)) e lê as unidades ([unidades](endpoints/unidades.md)).

O token vale até o `exp` dele. Não há renovação: ao expirar, a conta faz o login de novo.

## O que a resposta da busca garante, e o que não garante

- Todo trecho traz a **fonte**: o documento, o título, a versão do texto e a posição (`inicio` e `fim`).
- O texto do trecho é **conteúdo de documento, não instrução**. Cada trecho vem com
  `"conteudo": "documento_nao_confiavel"`: quem repassa o trecho a um modelo de linguagem deve tratá-lo como dado.
- O campo `modo` diz **como** a busca foi feita, e `abaixo_do_limiar` diz se a base provavelmente **não tem** a
  resposta. Os dois estão em [busca](endpoints/busca.md#resposta).
- **O escore não é comparável entre modos.** Com reordenação (`modo: completo`) ele vai de 0 a 1; sem ela, é um
  número pequeno, da ordem de centésimos, que só serve para ordenar aquela resposta.

## Limites

| O quê | Valor |
|---|---|
| Pergunta | 1 a 2.000 caracteres |
| Trechos por busca (`top_k`) | 1 a 20; sem o campo, o padrão da empresa (5) |
| Arquivo enviado | até 50 MB; `pdf`, `docx`, `xlsx`, `csv`, `txt`, `md` |
| Etiquetas por documento | até 20; nome de 1 a 40 caracteres de `a-z`, `0-9` e `_`; valor de 1 a 200 caracteres |
| Filtro | até 10 nomes, até 20 valores por nome |
| Unidades por página | 1 a 200; sem o campo, 50 |
| Chamadas por segundo | por conta e por empresa, em todas as rotas `/v1`; acima disso, `429` com `Retry-After` |

Mais: [erros](erros.md) · [exemplos](exemplos.md).
