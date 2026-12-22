# ADR-003: Dinheiro em Decimal/centavos e proteção contra condições de corrida

**Status:** Aceito · **Versão pública resumida**

## Contexto

Em um PDV, um centavo errado vira diferença de caixa e perda de confiança. `float` não representa valores decimais com exatidão (`0.1 + 0.2 != 0.3`). Além disso, dois caixas vendendo o mesmo item ao mesmo tempo podem gerar estoque negativo ou pagamento duplicado.

## Decisão

- **Zero `float` em dinheiro.** Todo valor monetário é `Decimal` ou inteiro em centavos, com regras de arredondamento explícitas.
- Operações críticas (baixa de estoque, fechamento de venda, saldo) usam **proteção atômica contra TOCTOU** (*time-of-check to time-of-use*): a verificação e a escrita acontecem na mesma operação atômica.
- O comportamento foi **testado sob concorrência com 30 threads simultâneas**.
- **Webhooks de pagamento são idempotentes**: o mesmo evento recebido duas vezes não gera efeito duplicado.
- Pix com **QR EMV offline** e **Pix dinâmico multi-provedor com fallback**.
- Preços e comissões são **validados no servidor**; o valor enviado pela tela nunca é tomado como verdade.

## Consequências

**Positivas**
- Caixa fecha ao centavo.
- Sem venda duplicada ou estoque negativo por corrida entre caixas.

**Negativas / trade-offs**
- Mais disciplina no código: conversões explícitas e revisão de cada cálculo.
- Testes de concorrência são mais lentos e exigem ambiente controlado.
