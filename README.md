# Transfer Ledger Engine

Motor de transferências financeiras (estilo Pix/conta digital) desenvolvido em Java puro com foco em precisão numérica, rastreabilidade e regras de negócio desacopladas.

> **Status:** Em desenvolvimento (v1 - Java puro e POO)

## O que este projeto resolve
Simula a movimentação de saldo entre contas digitais sem perder histórico nem processar cobranças duplicadas:
- Cada transferência gera dois lançamentos imutáveis no *ledger* (débito na origem e crédito no destino).
- Validação de valores, saldo disponível e limite diário com exceções customizadas.
- Controle de idempotência para evitar débitos duplos em requisições reenviadas.

## Decisões Técnicas (em construção)
- **`BigDecimal`:** para evitar erros de precisão de ponto flutuante (`double`/`float`) em cálculos monetários.
- **Ledger imutável:** em vez de apenas sobrescrever o saldo, toda movimentação é registrada como um evento imutável e auditável.
- **Idempotência:** uso de chave única por operação (ex.: UUID) para impedir processamento duplicado.
- **Exceções customizadas:** tratamento explícito de regras de negócio (`SaldoInsuficienteException`, `LimiteDiarioExcedidoException`, `ValorInvalidoException`).

## Roadmap de Evolução
- [ ] v1: Modelagem em Java puro + POO + validações e testes unitários
- [ ] v2: Persistência em PostgreSQL com integridade transacional
- [ ] v3: Exposição como API REST com Spring Boot

## Como rodar
*(Seção será atualizada assim que a primeira versão executável estiver pronta.)*