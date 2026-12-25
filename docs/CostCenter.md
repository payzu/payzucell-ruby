# PayzuCell::CostCenter

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do centro de custo. | [optional] |
| **name** | **String** | Nome do centro de custo. | [optional] |
| **code** | **String** | Código contábil da empresa; nulo sem código. | [optional] |
| **created_at** | **String** | Criação do centro de custo em UTC. | [optional] |
| **updated_at** | **String** | Última alteração do centro de custo em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CostCenter.new(
  id: null,
  name: null,
  code: null,
  created_at: null,
  updated_at: null
)
```

