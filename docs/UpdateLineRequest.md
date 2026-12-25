# PayzuCell::UpdateLineRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **nickname** | **String** | Apelido da linha, sem caractere de controle. Os espaços das pontas não contam no tamanho. Nulo ou texto vazio tira o apelido. | [optional] |
| **cost_center_id** | **String** | Centro de custo da empresa para a linha; nulo tira a linha do centro de custo. | [optional] |
| **group_id** | **String** | Grupo de linhas da empresa para a linha; nulo tira a linha do grupo. | [optional] |
| **next_plan_id** | **String** | Plano que entra na próxima renovação, sem cobrança agora; nulo desfaz o agendamento, e o plano atual também. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::UpdateLineRequest.new(
  nickname: null,
  cost_center_id: null,
  group_id: null,
  next_plan_id: null
)
```

