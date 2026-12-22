# ADR-001: Operação offline-first no balcão com sincronização serverless

**Status:** Aceito · **Versão pública resumida** (sem detalhes internos)

## Contexto

Lojas de bairro sofrem com quedas de internet. Um sistema 100% web para de vender quando a conexão cai, e cada venda perdida é dinheiro perdido. Ao mesmo tempo, o dono quer acompanhar a loja pelo celular e ter backup fora do computador.

## Decisão

- O sistema roda **localmente no Windows da loja**: Python 3.12 embeddable, Django servido por Waitress e banco SQLite em modo **WAL** (leituras e escritas concorrentes sem travar o caixa).
- Outros aparelhos da loja (celular, segundo PC) entram pelo **Modo Rede Local**, conectando-se por **QR Code** ao computador principal, sem passar pela internet.
- Quando há conexão, o app local **sincroniza** com microsserviços **serverless no Google Cloud Run**, que guardam dados em **Firestore** e backups em **Cloud Storage**.
- Os PWAs (App do Dono, Catálogo, Contador, Parceiros, Banho & Tosa) falam apenas com a nuvem.

## Consequências

**Positivas**
- O balcão continua vendendo se a internet cair.
- Custo de nuvem baixo: o serverless só cobra quando há tráfego.
- O dono tem visão remota quando a loja está on-line.

**Negativas / trade-offs**
- Sincronização e consistência eventual exigem cuidado (ordenação, idempotência, conflitos).
- O app precisa ser instalado e atualizado em cada computador, o que motivou o [ADR-002](ADR-002-pki-ed25519.md).
- Funções remotas (como o App do Dono) dependem de internet; a comunicação comercial deixa isso explícito.
