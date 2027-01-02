# auth — guia do serviço

> **Papel:** **emissão de token (login)** — autentica credenciais e devolve um **token de acesso** com
> as informações de identidade (usuário, papéis, organizações, tenants). É a **porta de entrada de
> identidade**: obtenha aqui o token e use-o em `Authorization` nos demais serviços. Forma o IAM da
> plataforma junto com o [orgid](../orgid/README.md) (auth **emite**; orgid **administra**; todos os
> demais **validam**). Pré-requisitos: [conceitos](../02-conceitos.md), [autenticação](../06-autenticacao.md).

## Contents
- Papel e o ciclo emite→valida
- Dois domínios (`/up` e `/ua`)
- Índice de endpoints
- O que o login retorna (token + claims)
- Fluxo de login (ciclo de vida)
- Pontos de coordenação
- Pitfalls (checklist do agente)

---

## Papel e o ciclo emite→valida

```
cliente ── credenciais ──▶ auth  ── valida (orgid) ──▶ emite TOKEN ──▶ cliente
                                                                  │
   cliente usa Authorization: Bearer <token> ──▶ forger / crs / q / br / filer / orgid
                                                  (cada um VALIDA o token; auth não valida)
```

auth **emite**; **não valida** token (validação é de cada serviço consumidor). O token carrega a
identidade completa para que os demais autorizem **sem** reconsultar a cada chamada.

## Dois domínios (`/up` e `/ua`)

| Prefixo | Domínio | Quem autentica |
|---|---|---|
| `/up` | **plataforma** | contas/parceiros que operam a plataforma (papéis `API_*`). |
| `/ua` | **externo** | usuários finais dos sistemas construídos sobre a plataforma. |

Espelha os domínios do [orgid](../orgid/README.md). No `/ua`, o login também **descobre os tenants** do
usuário (via forger) e os inclui no token.

## Índice de endpoints

> Endpoints de **login** são públicos (sem token); a **renovação** exige o token atual. Endpoints
> internos/observabilidade não constam.

| Operação | Método · Path | Documento |
|---|---|---|
| Login (plataforma) | `POST /up/sign-in` | [endpoints/sign-in.md](endpoints/sign-in.md) |
| Login (externo) | `POST /ua/sign-in` | [endpoints/sign-in.md](endpoints/sign-in.md) |
| Renovar token | `GET /up/sign-in/renew` | [endpoints/renovar.md](endpoints/renovar.md) |
| Chave pública do token ES256 (JWKS) | `GET /ua/.well-known/jwks.json` | [endpoints/sign-in.md](endpoints/sign-in.md#token-es256-e-chave-pública-jwks) |

Erros: [erros.md](erros.md). Exemplos: [exemplos.md](exemplos.md). Contrato de fio: [openapi.yaml](openapi.yaml).

## O que o login retorna (token + claims)

Resposta de sucesso (`200`):

```jsonc
{ "accessToken": "<token de acesso>", "tokenType": "Bearer",
  "id": 0, "username": "...", "name": "...", "email": "...",
  "roles": ["..."], "mcpSessionId": "<uuid da sessão>" }
```

O **token de acesso** (`accessToken`) é o que vai em `Authorization: Bearer <token>`. É de **curta duração** —
renove pelo endpoint de renovação. (A plataforma também usa um token de renovação de duração maior,
internamente.) Para chamar os serviços, repasse o token como veio; para ler a identidade, decodifique os
claims abaixo.

### Claims do token de acesso

O token é um JWT. Os claims desta tabela são **contrato estável**: mudança de nome, tipo ou forma sai antes no
[CHANGELOG](../CHANGELOG.md). Claim fora da tabela não é contrato. O `accessTokenEs256` leva os mesmos claims
([sign-in — JWKS](endpoints/sign-in.md#token-es256-e-chave-pública-jwks)).

> ⚠️ **`roles`, `authorities`, `orgs`, `tenantIds` e `tenants` são TEXTO com JSON dentro**, e não array:
> decodifique o JWT e depois faça o parse do valor do claim.

| Claim | Tipo | Forma |
|---|---|---|
| `iss` | string | sempre `YC-AuthService` |
| `sub` | string | id numérico da conta, como texto |
| `iat`, `exp` | número | emissão e expiração, em segundos |
| `username` | string | identificador do usuário |
| `domain` | string | `up` (conta de plataforma) ou `ua` (conta de aplicação): de qual domínio é a conta do `username`, que não é único entre os dois. **Ainda não implantado** ([CHANGELOG](../CHANGELOG.md), 1.170) |
| `email` | string | e-mail da conta |
| `status` | string | status da conta |
| `roles` | texto: lista JSON de strings | um item por papel: `"<papel>:<org>:<status>:<rótulo>"`; parte sem valor vem `--` |
| `authorities` | texto: lista JSON de strings | o nome de cada papel **ativo**, com o prefixo `ROLE_` |
| `orgs` | texto: lista JSON de objetos | `{ "name", "owner", "alias", "status" }`; chave sem valor fica de fora |
| `tenantIds` | texto: lista JSON de strings | o `tenantId` de cada tenant |
| `tenants` | texto: lista JSON de strings | um item por tenant: `"<dono do projeto>:<projeto>:<dataschema>:<tenantId>:<tenantSecret>"` |

Para identificar o tenant, use o `tenantId` (o 4º campo de `tenants`, ou o claim `tenantIds`).

Exemplo de payload decodificado, de um login em `/ua` (valores ilustrativos; o `tenantSecret` está mascarado):

```jsonc
{
  "iss": "YC-AuthService", "sub": "42", "iat": 1764280000, "exp": 1764283600,
  "username": "maria", "email": "maria@exemplo.com", "status": "ACTIVE",
  "roles": "[\"CLIENTE:acme:ACTIVE:Cliente\"]",
  "authorities": "[\"ROLE_CLIENTE\"]",
  "orgs": "[{\"name\":\"acme\",\"owner\":\"\",\"alias\":\"\",\"status\":\"\"}]",
  "tenantIds": "[\"<tenantId>\"]",
  "tenants": "[\"acme:loja:loja:<tenantId>:********\"]"
}
```

**No `/up`** (e no renew, que é do `/up`), a forma muda em três pontos: `roles` vem
`"<papel>:--:<status>:--"`, sem org nem rótulo; o `name` de cada item de `orgs` vem `"<org>/<papel>"`; e
`tenantIds` e `tenants` vêm `"[]"`.

## Fluxo de login (ciclo de vida)

1. **Recebe** `{ username, password }` em `/up/sign-in` ou `/ua/sign-in`.
2. **Valida credenciais** consultando o serviço de identidade (orgid): existência, senha, status, papéis.
3. **Descobre contexto** — organizações/papéis; no `/ua`, também os **tenants** do usuário (via forger).
4. **Emite o token** com os claims de identidade; registra a **sessão** (login novo invalida sessões
   anteriores do mesmo usuário — sessão única).
5. **Responde** `200` com token + dados. Conta **pendente** (em validação) → `403`; credencial inválida → `401`.

## Pontos de coordenação

- **CP-12** — auth **emite** o token que **todos** os demais serviços **validam** (mesmo segredo
  compartilhado). É o início da cadeia de autorização. Quem não pode guardar o segredo valida o
  `accessTokenEs256` pela chave pública ([sign-in — JWKS](endpoints/sign-in.md#token-es256-e-chave-pública-jwks)).
- auth → **orgid** (validar credenciais, obter usuário/papéis/organizações).
- auth → **forger** (no `/ua`, descobrir os tenants do usuário para o token).
- auth → **cache** (registrar a sessão; sessão única por usuário).

Ver [coordenação](../coordenacao.md) e [autenticação](../06-autenticacao.md).

## Pitfalls (checklist do agente)

- [ ] **Autentique primeiro:** obtenha o token no auth **antes** de chamar qualquer endpoint autenticado.
- [ ] Escolha o domínio certo: `/up` (plataforma) vs `/ua` (externo).
- [ ] Conta **pendente** → `403` (ative a conta antes — ver [orgid/registro](../orgid/endpoints/publico.md)).
- [ ] Token é de **curta duração** — trate `401` por expiração renovando (`/up/sign-in/renew`).
- [ ] **Login novo invalida o anterior** (sessão única) — não mantenha dois tokens ativos do mesmo usuário.
- [ ] Ao ler claims do token: `roles`, `authorities`, `orgs`, `tenantIds` e `tenants` são **texto com JSON** —
  faça o parse do valor, não espere array.
