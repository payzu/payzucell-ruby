# PayzuCell::UpdateCostCenterRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome do centro de custo, único entre os ativos do ambiente. | [optional] |
| **code** | **String** | Código contábil da empresa, único entre os ativos do ambiente; nulo sem código. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::UpdateCostCenterRequest.new(
  name: null,
  code: null
)
```

