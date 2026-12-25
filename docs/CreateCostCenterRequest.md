# PayzuCell::CreateCostCenterRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome do centro de custo, único entre os ativos do ambiente. |  |
| **code** | **String** | Código contábil da empresa, único entre os ativos do ambiente; nulo sem código. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateCostCenterRequest.new(
  name: null,
  code: null
)
```

