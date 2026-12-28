# PM-001: Backup reenviado em loop a cada 20 minutos

**Status:** Resolvido em produção · **Versão pública resumida** (sem nomes de recursos, rotas ou identificadores internos)

## Resumo

O backup das lojas é enviado para dois destinos: o Google Drive e uma segunda cópia no Google Cloud Storage. O envio ao Drive dava certo, mas a segunda cópia falhava com um erro (`Forbidden` ou `500`) que não aparecia para ninguém. O resultado era um **reenvio do backup em loop a cada 20 minutos**, gastando rede e armazenamento sem avisar.

## Impacto

- Tráfego e escrita repetidos sem necessidade, a cada ciclo.
- Risco de mascarar uma falha real de backup, já que o sintoma visível era "está enviando".
- O cliente não via erro nenhum, e esse era justamente o problema.

## Como foi detectado

Pela observação do comportamento em produção: o mesmo backup aparecia sendo enviado repetidamente, em intervalos regulares, mesmo depois de um envio bem-sucedido ao Drive.

## Correção

- **Backoff:** depois de uma falha, a próxima tentativa espera cada vez mais, em vez de repetir no mesmo ritmo.
- **Deduplicação:** um backup que já foi enviado não é enviado de novo só porque a segunda cópia falhou.
- O erro da segunda cópia passou a ser tratado e registrado, em vez de ficar silencioso.

Depois da correção, os reenvios em loop caíram a **zero em produção**.

## Lições

1. Um erro silencioso é pior que um erro barulhento: se ninguém vê, ninguém corrige.
2. Toda rotina que tenta de novo precisa de backoff e de uma forma de saber que o trabalho já foi feito.
3. "Deu certo em um destino" e "deu certo em todos" são estados diferentes e precisam ser tratados separadamente.
