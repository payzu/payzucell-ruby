# PayzuCell::LineCostCenter

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do centro de custo. | [optional] |
| **name** | **String** | Nome do centro de custo. | [optional] |
| **code** | **String** | Código contábil; nulo sem código. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineCostCenter.new(
  id: null,
  name: null,
  code: null
)
```

