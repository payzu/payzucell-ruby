# PayzuCell::LineOperation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da ação. | [optional] |
| **type** | **String** | Operação pedida à operadora. | [optional] |
| **status** | **String** | Situação da ação. Em unknown, a operadora não respondeu ou a execução parou sem resultado; confira a linha antes de repetir. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **external_id** | **String** | external_id enviado no pedido, como veio; nulo quando o pedido não teve. | [optional] |
| **attempt_count** | **Integer** | Quantas vezes a ação já foi executada na operadora. | [optional] |
| **line** | [**LineOperationLine**](LineOperationLine.md) | Linha da ação no momento do pedido. | [optional] |
| **customer** | [**AccountCompany**](AccountCompany.md) | Titular da linha. | [optional] |
| **created_at** | **String** | Data e hora do pedido em UTC. | [optional] |
| **run_at** | **String** | Data e hora marcada para a execução em UTC. | [optional] |
| **finished_at** | **String** | Fim da execução em UTC; nulo enquanto a ação não terminou. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineOperation.new(
  id: null,
  type: null,
  status: null,
  environment: null,
  external_id: null,
  attempt_count: null,
  line: null,
  customer: null,
  created_at: null,
  run_at: null,
  finished_at: null
)
```

