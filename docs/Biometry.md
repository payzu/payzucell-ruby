# PayzuCell::Biometry

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Situação da biometria. | [optional] |
| **url** | **String** | Link da biometria para o titular. | [optional] |
| **rejection_reason** | **String** | Motivo da recusa, quando houver. | [optional] |
| **requested_at** | **String** | Quando a biometria foi pedida, em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Biometry.new(
  status: null,
  url: null,
  rejection_reason: null,
  requested_at: null
)
```

