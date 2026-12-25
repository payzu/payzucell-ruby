# PayzuCell::LinePortability

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da portabilidade; abre POST /v1/portabilities/{portabilityId}/cancellations. | [optional] |
| **status** | **String** | Situação da portabilidade. | [optional] |
| **stage** | **String** | Etapa da portabilidade. Em awaiting_sms, falta o titular responder o SMS no chip antigo. Em customer_confirmation, falta a confirmação do titular. Em other, label traz o texto da operadora. Nula antes da primeira conferência. | [optional] |
| **waiting_on** | **String** | De quem a portabilidade depende agora. customer é o titular; donor_carrier, a operadora de origem; provider, a nossa operadora. Nulo quando não depende de ninguém. | [optional] |
| **terminal** | **Boolean** | Indica se a portabilidade chegou a uma etapa final. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **ported_number** | **String** | Número trazido de outra operadora, com 55 e DDD. | [optional] |
| **donor_carrier** | **String** | Operadora de origem. | [optional] |
| **label** | **String** | Etapa em português para o cliente. | [optional] |
| **customer_action** | **String** | O que o cliente precisa fazer agora. | [optional] |
| **line** | [**LineOperationLine**](LineOperationLine.md) | Linha. | [optional] |
| **customer** | [**AccountCompany**](AccountCompany.md) | Titular da linha. | [optional] |
| **window_at** | **String** | Data e hora da janela de portabilidade em UTC; nula até a operadora informar. | [optional] |
| **created_at** | **String** | Data e hora do pedido da portabilidade em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LinePortability.new(
  id: null,
  status: null,
  stage: null,
  waiting_on: null,
  terminal: null,
  environment: null,
  ported_number: null,
  donor_carrier: null,
  label: null,
  customer_action: null,
  line: null,
  customer: null,
  window_at: null,
  created_at: null
)
```

