# PayzuCell::UpdateLinesCostCenterRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cost_center_id** | **String** | Centro de custo aplicado às linhas; nulo tira o centro de custo delas. |  |
| **items** | [**Array&lt;UpdateLinesCostCenterRequestItem&gt;**](UpdateLinesCostCenterRequestItem.md) | Linhas que recebem o centro de custo, sem repetir. A posição de cada uma volta nos resultados da tarefa. |  |
| **external_id** | **String** | Identificador do lote para quem chama; volta como veio em external_id da tarefa. Repetido com o mesmo corpo devolve a mesma tarefa; com outro corpo responde 409 PZC004. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::UpdateLinesCostCenterRequest.new(
  cost_center_id: null,
  items: null,
  external_id: null
)
```

