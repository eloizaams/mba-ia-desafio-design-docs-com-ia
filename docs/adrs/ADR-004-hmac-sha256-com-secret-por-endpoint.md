# ADR-004 — Assinatura HMAC-SHA256 com secret única por endpoint e rotação com grace period

## Status

Aceito — decidido em reunião técnica ([09:22] Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h").

## Contexto

Os webhooks expõem dados de pedidos a endpoints fora da nossa infraestrutura. O cliente precisa conseguir validar que a requisição veio realmente de nós e que ninguém adulterou o payload no caminho ([09:19] Sofia). Já houve caso real de cliente que vazou secret em log da própria aplicação ([09:22] Diego) — o raio de dano de um vazamento importa tanto quanto a assinatura em si.

## Decisão

- **Assinar o corpo do request com HMAC-SHA256**, enviando a assinatura no header `X-Signature`; o cliente verifica do lado dele com a secret compartilhada ([09:20] Sofia).
- **Secret única por endpoint de webhook** (armazenada na configuração junto de url, customer_id e estado ativo — [09:21] Bruno/Sofia). Não existe secret global da plataforma.
- **Rotação self-service**: endpoint na API para o cliente pedir nova secret; a antiga permanece válida por **24 horas em paralelo** (grace period) para migração dos sistemas do cliente, e depois morre ([09:21] Sofia).
- Complementos de transporte definidos na mesma discussão: URL de webhook obrigatoriamente `https` (recusada com erro de validação no schema Zod — [09:23] Sofia) e header `X-Timestamp` no envio para o cliente poder detectar replay attack ([09:44] Diego).

## Alternativas Consideradas

### Secret global da plataforma — descartada

Uma única secret para todos os clientes simplificaria a gestão, mas "se vaza uma, vaza tudo" ([09:21] Sofia). O caso real de vazamento em log de cliente ([09:22] Diego) torna o blast radius inaceitável.

### Outros algoritmos de assinatura — descartados implicitamente

HMAC-SHA256 é o padrão de mercado; "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia). Adotar algo diferente aumentaria o custo de integração dos clientes sem ganho de segurança relevante.

## Consequências

**Positivas:**

- Autenticidade e integridade verificáveis pelo cliente com ferramentas padrão de mercado ([09:20] Sofia).
- Vazamento de uma secret compromete apenas um endpoint de um cliente; contenção por design ([09:21] Sofia).
- Rotação sem downtime de verificação (janela de 24h com as duas secrets válidas) ([09:21] Sofia).

**Negativas / trade-offs aceitos:**

- Durante o grace period, o sistema precisa assinar/aceitar duas secrets por endpoint — estado adicional (secret anterior + expiração) na configuração.
- Gestão de secret passa a ser responsabilidade compartilhada com o cliente (guarda e verificação do lado dele).
- A revisão de segurança do código de HMAC e geração de secret é pré-requisito de deploy — ao menos dois dias úteis reservados pela Sofia ([09:46] Sofia).

## Relacionados

- Os headers de envio completos e o algoritmo de verificação estão detalhados no FDD. Complementa: [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (identidade do evento que o cliente deduplica).
