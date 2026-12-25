# PayzuCell::CreateLineSecurityCodeRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **action** | **String** | Operação que o código libera. sim_swap é a troca de chip, esim é o download do eSIM e port_in é o pedido de portabilidade. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateLineSecurityCodeRequest.new(
  action: null
)
```

