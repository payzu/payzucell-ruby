# PayzuCell::Account

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **environment** | **String** | Ambiente da chave que chamou. | [optional] |
| **company** | [**AccountCompany**](AccountCompany.md) | Empresa dona da chave. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Account.new(
  environment: null,
  company: null
)
```

