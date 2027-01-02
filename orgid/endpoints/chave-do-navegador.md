# orgid · chave do navegador da pessoa (`/up/browser-key`, `/ua/browser-key`)

> A **chave do navegador** (passkey) com que a pessoa assina os atos que são dela. Aqui a pessoa inscreve a
> **parte pública** da chave, logada e com a senha; a chave privada nunca sai do aparelho. Quem confere a assinatura
> de um ato lê a parte pública em [condução de agentes](conducao-de-agentes.md). Guia: [../README.md](../README.md).
> Erros: [../erros.md](../erros.md).
>
> **Disponibilidade:** no código de integração do orgid e do auth; ainda não implantado. Ver o [CHANGELOG](../../CHANGELOG.md), 1.170.

## Contents
- De quem é a chave
- Como se inscreve
- POST /{up|ua}/browser-key/challenge — pedir o desafio
- POST /{up|ua}/browser-key — inscrever a chave
- GET /{up|ua}/browser-key — as chaves da própria conta
- DELETE /{up|ua}/browser-key/{credentialId} — remover uma chave
- O que o orgid não faz
- Pitfalls

---

## De quem é a chave

A chave é da **conta**, e a conta é o par (domínio, `username`): conta de plataforma em `/up/browser-key`, conta de
aplicação em `/ua/browser-key`. O domínio do caminho tem de ser o do claim `domain` do token
([auth](../../auth/README.md#o-que-o-login-retorna-token--claims)): token do outro domínio, ou token sem o claim,
responde `403`. Uma conta pode ter várias chaves, uma por aparelho.

## Como se inscreve

1. A casca pede o desafio (`POST …/browser-key/challenge`).
2. O navegador **cria** a chave (`navigator.credentials.create`) e guarda dela: o id (`rawId`), a chave pública
   (`response.getPublicKey()`, o DER *SubjectPublicKeyInfo*) e o algoritmo (`response.getPublicKeyAlgorithm()`).
3. O navegador **assina o desafio** com a chave recém-criada (`navigator.credentials.get`, com o desafio de (1) em
   `challenge` e o id em `allowCredentials`).
4. A casca envia tudo, com a **senha atual** da conta (`POST …/browser-key`).

A assinatura de (3) é a prova de que quem inscreve tem a chave privada. O desafio vale **5 minutos** e serve **uma
vez**.

## POST /{up|ua}/browser-key/challenge — pedir o desafio

Sem corpo. **Resposta** `200`:

```json
{ "challenge": "<base64url, 32 bytes>", "expiresAt": 1767373500000 }
```

## POST /{up|ua}/browser-key — inscrever a chave

**Corpo** (JSON). Os campos binários vão em **base64url**, com ou sem preenchimento:

| Campo | Tipo | Obrig. | Significado |
|---|---|---|---|
| `password` | string | sim | a senha atual da conta |
| `challenge` | string | sim | o desafio recebido |
| `credentialId` | string | sim | o id da chave (`rawId`), até 1023 bytes |
| `publicKey` | string | sim | a chave pública, DER *SubjectPublicKeyInfo* |
| `algorithm` | número | sim | `-7` (ES256) ou `-257` (RS256) |
| `clientDataJSON` | string | sim | o da assinatura do desafio |
| `authenticatorData` | string | sim | o da assinatura do desafio |
| `signature` | string | sim | a assinatura do desafio |

O que se confere, nesta ordem: a senha; que o `clientDataJSON` é de assinatura (`type` = `webauthn.get`) e traz o
desafio; que a pessoa esteve presente; que o `rpId` da chave é o host da origem da página ou um sufixo dele; a
assinatura com a `publicKey` enviada; e, por fim, que o desafio é da conta, não venceu e não foi usado.

**Resposta** `201`:

```json
{ "credentialId": "<base64url>", "algorithm": -7, "rpId": "exemplo.com.br", "createdAt": 1767373400000 }
```

`400` — campo ausente ou malformado, assinatura que não confere, desafio desconhecido, vencido ou já usado ·
`401` — senha errada · `403` — token de outro domínio ou sem o claim `domain` · `409` — esse `credentialId` já está
inscrito. Em qualquer recusa **nada é gravado**; e só a inscrição que passou por todas as conferências gasta o desafio.

## GET /{up|ua}/browser-key — as chaves da própria conta

**Resposta** `200`: `{"keys":[{"credentialId","algorithm","rpId","createdAt"}]}`, da mais antiga para a mais nova.

## DELETE /{up|ua}/browser-key/{credentialId} — remover uma chave

**Resposta** `200 {"credentialId", "removed": true}` · `404` — a conta não tem essa chave. A chave removida deixa de
ser devolvida a quem confere.

## O que o orgid não faz

- **Não confere a assinatura de um ato** nem guarda o texto assinado: devolve a parte pública a quem confere.
- **Não limita o site em que a chave nasceu**: guarda e devolve o `rpId`, e quem confere decide se o aceita.
- **Não guarda chave privada.**

## Pitfalls

- **A chave só assina em página sob o `rpId` dela.** A página onde a chave nasce e a página onde a pessoa assina
  precisam partilhar o `rpId`.
- **A assinatura do navegador não é sobre o texto puro**: é sobre `authenticatorData` seguido do SHA-256 do
  `clientDataJSON`, e o que se quer assinar entra como `challenge` dentro do `clientDataJSON`.
- **`algorithm` é número**, não texto: `"-7"` é `400`.
- **Token emitido antes de o claim `domain` existir não serve**: faça login de novo.
