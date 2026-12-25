# PayzuCell::GetLineEsimRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **security_code** | **String** | Código de segurança (action esim), enviado ao e-mail da conta da empresa por POST /v1/lines/{lineId}/security/codes. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::GetLineEsimRequest.new(
  security_code: null
)
```

