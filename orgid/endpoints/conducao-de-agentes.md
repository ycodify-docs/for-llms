# orgid · condução de agentes (`/up/agent-conduction`, `/ua/agent-conduction`)

> A **marca** que dá a um papel o poder de **conduzir agentes**, e a leitura, por uma conta autorizada pela
> organização, de quem a tem. Serve a quem precisa saber, **sem o token da pessoa**, se uma conta conduz agentes
> numa organização e quando deixa de conduzir. Guia: [../README.md](../README.md). Erros: [../erros.md](../erros.md).
>
> **Disponibilidade:** no código de integração do orgid; ainda não implantado. Ver o [CHANGELOG](../../CHANGELOG.md), 1.168.

## Contents
- O que é a marca e quem conduz
- Quem liga a marca e quem lê
- PUT /up/agent-conduction/{org}/role/{domain}/{role} — ligar ou desligar a marca
- GET /up/agent-conduction/{org} — papéis marcados e leitores
- PUT /up/agent-conduction/{org}/reader/{username} — autorizar o leitor
- DELETE /up/agent-conduction/{org}/reader/{username} — revogar o leitor
- GET /ua/agent-conduction/{org}/account/{domain}/{username} — uma conta
- GET /ua/agent-conduction/{org}/conductors — todas as contas que conduzem
- GET /ua/agent-conduction/{org}/account/{domain}/{username}/browser-keys — as chaves do navegador da conta
- Pitfalls

---

## O que é a marca e quem conduz

A marca é do **papel**, em **uma organização**. Nenhum papel a tem de nascença, nem o de administrador.

| `{domain}` | Papel | Onde a marca vale |
|---|---|---|
| `ua` | papel de **aplicação** cujo dono (`owner`) é `{org}` | naquele papel |
| `up` | papel de **plataforma**: `API_MASTER`, `API_ENGINEER`, `API_ANALYST`, `API_FINANCIAL`, `API_GUEST`, `SKOS_MASTER`, `SKOS_ANALYST` | naquele papel **em `{org}`**; nas outras organizações, não |

**Uma conta conduz agentes em `{org}`** quando as três coisas valem: a conta está `ACTIVE`; ela tem um vínculo
**ativo** com um papel de `{org}`; e esse papel leva a marca.

A conta se identifica pelo **par** (`domain`, `username`): o mesmo `username` pode existir como conta de
plataforma e como conta de aplicação, e são contas diferentes.

## Quem liga a marca e quem lê

| Rota | Credencial |
|---|---|
| `/up/agent-conduction/{org}/**` | token de **plataforma** com **administrador** (`API_MASTER`) em `{org}`. Engenheiro → `403` |
| `/ua/agent-conduction/{org}/**` | token da conta de **aplicação** que o administrador de `{org}` autorizou como **leitora**. Qualquer outra → `403`. O token tem de trazer o claim `domain` igual a `ua`: token de plataforma, ou emitido antes de o claim existir, → `403` |

A conta leitora **não recebe papel** em `{org}`, e `{org}` **não precisa estar no token** dela: a autorização é
conferida a cada chamada. Uma organização pode ter mais de uma leitora, e a mesma conta pode ser leitora de várias.

`{org}` é o nome da organização, em minúsculas.

## PUT /up/agent-conduction/{org}/role/{domain}/{role} — ligar ou desligar a marca

**Corpo** (JSON): `{"conductsAgents": true}` liga; `{"conductsAgents": false}` desliga. Corpo sem esse campo
booleano é `400`, nunca "desligado".

**Resposta** `200`:

```json
{ "org": "exemplo", "domain": "ua", "role": "gerente", "conductsAgents": true }
```

`400` — `{domain}` fora de `ua`/`up`, ou `{role}` que não é papel de plataforma quando `{domain}` é `up` ·
`403` sem administrador · `404` — papel de aplicação que não existe em `{org}`. Repetir a chamada não muda nada.

## GET /up/agent-conduction/{org} — papéis marcados e leitores

**Resposta** `200`:

```json
{
  "org": "exemplo",
  "roles": [ { "domain": "ua", "role": "gerente" }, { "domain": "up", "role": "API_ENGINEER" } ],
  "readers": [ "leitora" ]
}
```

## PUT /up/agent-conduction/{org}/reader/{username} — autorizar o leitor

Autoriza a conta de **aplicação** `{username}` a ler, de `{org}`, os vínculos e a marca. Sem corpo.

**Resposta:** `200 {"org", "reader", "authorized": true}` · `403` sem administrador · `404` — não há conta de
aplicação com esse `username` · `409` — há conta de **plataforma** com o mesmo `username`.

## DELETE /up/agent-conduction/{org}/reader/{username} — revogar o leitor

**Resposta:** `200 {"org", "reader", "authorized": false}` · `403` sem administrador. Revogar quem não era
leitor também responde `200`.

## GET /ua/agent-conduction/{org}/account/{domain}/{username} — uma conta

Os vínculos da conta com os papéis de `{org}` e se ela conduz agentes ali.

**Resposta** `200`:

```json
{
  "org": "exemplo", "domain": "ua", "username": "bia",
  "exists": true, "accountStatus": "ACTIVE", "conductsAgents": true,
  "roles": [
    { "role": "gerente", "status": "ACTIVE", "conductsAgents": true },
    { "role": "leitor", "status": "INACTIVE", "conductsAgents": false }
  ]
}
```

| Campo | Significado |
|---|---|
| `exists` | a conta existe naquele domínio |
| `accountStatus` | o estado da conta; `null` se ela não existe |
| `conductsAgents` | a resposta: a conta conduz agentes em `{org}` agora |
| `roles[]` | só os vínculos com papéis de `{org}`. `status` é `ACTIVE` quando o vínculo está ativo (no domínio `ua`, o papel também); senão `INACTIVE`. `conductsAgents` é a marca **do papel** |

Conta que **não existe** responde `200` com `exists: false`, `accountStatus: null`, `conductsAgents: false` e
`roles` vazio. `400` — `{domain}` fora de `ua`/`up` · `403` — quem chama não é leitora autorizada de `{org}`.

## GET /ua/agent-conduction/{org}/conductors — todas as contas que conduzem

Todas as contas que conduzem agentes em `{org}` **agora**, ordenadas por `domain` e `username`.

**Resposta** `200`:

```json
{ "org": "exemplo", "conductors": [ { "domain": "ua", "username": "bia" }, { "domain": "up", "username": "ana" } ] }
```

`403` — quem chama não é leitora autorizada de `{org}`.

**Para saber quando alguém deixa de conduzir:** peça a lista de tempos em tempos e compare com a anterior. Quem
sumiu perdeu o papel, a marca, o vínculo ativo ou a conta ativa. O orgid não avisa por conta própria.

## GET /ua/agent-conduction/{org}/account/{domain}/{username}/browser-keys — as chaves do navegador da conta

A parte pública das [chaves do navegador](chave-do-navegador.md) da conta, para conferir a assinatura de um ato.
Só devolve chave de conta que tem **vínculo** com papel de `{org}`, ativo ou não.

**Resposta** `200`:

```json
{
  "org": "exemplo", "domain": "ua", "username": "bia", "linked": true,
  "keys": [
    { "credentialId": "<base64url>", "publicKey": "<base64url do DER SubjectPublicKeyInfo>",
      "algorithm": -7, "rpId": "exemplo.com.br", "createdAt": 1767373400000 }
  ]
}
```

Conta sem vínculo com `{org}`, ou que não existe, responde `200` com `linked: false` e `keys` vazio. `algorithm` é
`-7` (ES256) ou `-257` (RS256). `400` — `{domain}` fora de `ua`/`up` · `403` — quem chama não é leitora autorizada
de `{org}`.

**Para conferir um ato:** a assinatura do navegador é sobre `authenticatorData` seguido do SHA-256 do
`clientDataJSON`; confira-a com a `publicKey`, e confira que o `challenge` do `clientDataJSON` é o do ato e que o
`rpId` é um que você aceita.

## Pitfalls

- **A marca é do papel, não da conta.** Desligá-la num papel tira o poder de todas as contas que só o tinham por ele.
- **Administrador não conduz por ser administrador.** `API_MASTER` só conduz se a marca for ligada nele, em `{org}`.
- **`conductsAgents` de `roles[]` não é o da conta**: papel marcado com vínculo inativo não faz a conta conduzir.
- **A leitora é sempre conta de aplicação.** O `username` de uma leitora autorizada não pode ser usado para
  registrar conta de plataforma (`409` em `POST /open/up/account`).
- **A lista é o estado de agora**, não um histórico: duas leituras iguais não dizem que nada mudou entre elas.
