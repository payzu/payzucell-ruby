# PayzuCell::LineEsim

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **iccid** | **String** | ICCID do chip. | [optional] |
| **lpa** | **String** | Código de ativação LPA; vira o QR do eSIM. | [optional] |
| **smdp** | **String** | Endereço SM-DP+. | [optional] |
| **matching_id** | **String** | Código de correspondência do perfil. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineEsim.new(
  iccid: null,
  lpa: null,
  smdp: null,
  matching_id: null
)
```

