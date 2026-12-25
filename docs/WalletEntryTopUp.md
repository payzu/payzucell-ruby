# PayzuCell::WalletEntryTopUp

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da recarga. | [optional] |
| **status** | **String** | Situação da recarga. | [optional] |
| **amount** | **String** | Valor da recarga, em reais. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WalletEntryTopUp.new(
  id: null,
  status: null,
  amount: null
)
```

