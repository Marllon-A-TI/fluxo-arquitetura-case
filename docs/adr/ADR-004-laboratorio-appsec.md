# ADR-004: Laboratório próprio de AppSec (OWASP) e caos de balcão

**Status:** Aceito · **Versão pública resumida** (sem detalhes internos)

## Contexto

O Fluxo roda no balcão de lojas reais, com leitor de código de barras, várias pessoas usando o sistema ao mesmo tempo e internet instável. Testes de unidade mostram que cada parte funciona sozinha, mas não mostram o que acontece quando alguém faz a coisa "errada" no pior momento. Também não havia orçamento para um pentest externo.

## Decisão

- Montar um **laboratório próprio e isolado**, separado de produção, para atacar o sistema de forma repetível.
- Organizar os ataques por categorias do **OWASP** (injeção, controle de acesso, falhas de configuração, entre outras) e somar cenários de **caos de balcão**: o que um operador ou um aparelho pode fazer de inesperado no dia a dia.
- Tratar cada cenário como um teste: ele roda, falha ou passa, e uma falha só sai da lista depois de corrigida e testada de novo.

## Resultado

- **322 cenários** executados e remediados. Situação atual: **0/322 falhas**.
- Exemplos de cenários cobertos:
  - **Leitor de código de barras em campo de dinheiro:** o leitor "digita" muito rápido e termina com Enter. Um código lido no campo errado não pode virar um valor de venda.
  - **Concorrência e idempotência:** o mesmo pedido enviado duas vezes, ou por dois aparelhos ao mesmo tempo, gera um único efeito.
  - **Profundidade de JSON na nuvem:** payloads aninhados de propósito são recusados antes de consumir recursos.

## Consequências

**Positivas**
- Segurança vira algo medido (cenários passando), não uma opinião.
- Erros de operação real, como o do leitor, são tratados com o mesmo rigor de um ataque.

**Negativas / trade-offs**
- O laboratório exige manutenção: cada nova funcionalidade precisa de cenários novos.
- Um laboratório próprio não substitui uma auditoria externa independente; ele reduz o risco, mas não o elimina.
