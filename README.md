# Ecossistema Fluxo: estudo de caso de arquitetura

[English version](README.en.md)

> Este repositório é **somente documental**. Não contém código do produto, chaves, endpoints internos nem segredos. O código do Fluxo é proprietário e privado.

**Produto ao vivo:** [erpfluxo.com.br](https://erpfluxo.com.br)
**Demos:** [Pet Shop](https://erpfluxo.com.br/demo/petshop/) · [Banho & Tosa](https://erpfluxo.com.br/demo/banho-tosa/) · [Perfumaria](https://erpfluxo.com.br/demo/perfumaria/)
**Autor:** Marllon Araújo de Oliveira, criador e único engenheiro do produto

## O problema

O comércio de bairro (pet shop, banho e tosa, hortifrúti, perfumaria) precisa de um sistema de gestão barato, que não pare quando a internet cai e que o dono consiga acompanhar de longe. Os sistemas comuns são 100% web (param sem internet) ou desktop isolados (sem visão remota).

## A solução em uma frase

Um ERP **offline-first** que roda no computador da loja e sincroniza com serviços **serverless** no Google Cloud, com um núcleo compartilhado entre vertentes de negócio.

## Visão de alto nível

```mermaid
flowchart LR
    subgraph Loja["Loja (Windows 10/11)"]
        APP["App local<br/>Python 3.12 embeddable · Django · Waitress"]
        DB[("SQLite WAL")]
        LAN["Celulares e outros PCs<br/>Modo Rede Local (QR Code)"]
        APP --- DB
        LAN -- rede da loja --> APP
    end
    subgraph Nuvem["Google Cloud"]
        RUN["Microsserviços no Cloud Run"]
        FS[("Firestore")]
        GCS[("Cloud Storage<br/>backups cifrados")]
        RUN --- FS
        RUN --- GCS
    end
    PWA["PWAs: App do Dono · Catálogo · Contador · Parceiros · Banho & Tosa"]
    APP -- "sincroniza quando há internet" --> RUN
    PWA --> RUN
```

## Escopo do produto

- **12 vertentes com instaladores publicados** sobre um núcleo compartilhado e modular (entre elas Pet Shop, Banho & Tosa, Hortifrúti e Perfumaria)
- **PWAs:** App do Dono (multi-lojas), Catálogo Online, Portal do Contador e outros
- **Distribuição:** instalador Windows (Inno Setup) com verificação de integridade

## Decisões de arquitetura (ADRs públicos)

| ADR | Decisão |
|---|---|
| [ADR-001](docs/adr/ADR-001-offline-first.md) | Operação offline-first no balcão com sincronização serverless |
| [ADR-002](docs/adr/ADR-002-pki-ed25519.md) | Licenças e atualizações assinadas com PKI Ed25519 |
| [ADR-003](docs/adr/ADR-003-engenharia-financeira-decimal.md) | Dinheiro em `Decimal`/centavos e proteção contra condições de corrida |
| [ADR-004](docs/adr/ADR-004-laboratorio-appsec.md) | Laboratório próprio de AppSec (OWASP) e caos de balcão: 322 cenários, 0 falhas abertas |
| [ADR-005](docs/adr/ADR-005-motor-midia-ffmpeg.md) | Motor de automação de mídia em Python + FFmpeg |

## Postmortems

| Caso | Resumo |
|---|---|
| [PM-001](docs/postmortem/PM-001-backup-reenvio-em-loop.md) | Erro silencioso na 2.ª cópia do backup gerava reenvio em loop a cada 20 min; zerado com backoff e deduplicação |

## Núcleo compartilhado

Um núcleo versionado (`fluxo-core`, Python/Django) concentra o que é comum a todas as vertentes (vendas, estoque, financeiro, caixa). Cada vertente acrescenta só as regras do seu domínio, sem copiar código. As vertentes fixam a versão exata do núcleo, e as migrations do núcleo são sempre aditivas.

## Segurança de aplicação

- CSP estrita (sem JS/CSS inline) e CORS fechado
- Defesas contra XSS, CSRF, SSRF (incluindo DNS rebinding e redirects), XXE, Formula/DDE Injection, Zip-Bomb, Path Traversal e IDOR entre lojas
- Cofre de credenciais via Windows DPAPI e backups cifrados, com atenção à LGPD
- Cadeia de suprimentos: bytecode compilado, verificação SHA-256, imagens Docker fixadas por digest `@sha256` e dependências com `--require-hashes`
- Laboratório próprio de AppSec e caos de balcão: **322 cenários executados e remediados (0/322 falhas)**, ver [ADR-004](docs/adr/ADR-004-laboratorio-appsec.md)
- Remediação de CVEs com `pip-audit`

## Qualidade

Mais de **3.500 testes automatizados**, cobrindo núcleo, nuvem, vertentes, Painel Central, contratos entre serviços e E2E visual em desktop e mobile.

## Stack

Python · Django · SQLite (WAL) · Waitress · Google Cloud Run · Firestore · Cloud Storage · Docker · PWA · Inno Setup · FFmpeg

## Contato

marllon.araujo.ti@gmail.com · [github.com/Marllon-A-TI](https://github.com/Marllon-A-TI)
