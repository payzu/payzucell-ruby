# PayzuCell::LineBalance

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **msisdn** | **String** | Número da linha, com DDI e DDD. | [optional] |
| **data_remaining_bytes** | **Integer** | Dados restantes em bytes (1 MB &#x3D; 1.048.576 bytes); nulo sem leitura da operadora. | [optional] |
| **voice_remaining_seconds** | **Integer** | Voz restante em segundos; nulo sem leitura da operadora. | [optional] |
| **sms_remaining_count** | **Integer** | SMS restantes; nulo sem leitura da operadora. | [optional] |
| **plan_expires_at** | **String** | Fim da franquia em UTC; nulo quando a operadora não informa. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineBalance.new(
  msisdn: null,
  data_remaining_bytes: null,
  voice_remaining_seconds: null,
  sms_remaining_count: null,
  plan_expires_at: null
)
```

