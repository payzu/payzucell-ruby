# PayzuCell::ErrorResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status_code** | **Integer** | O mesmo status HTTP da resposta. | [optional] |
| **error** | **String** | Nome do status HTTP em inglês. | [optional] |
| **message** | **String** | Explicação do erro para quem lê. | [optional] |
| **code** | **String** | Código estável do erro, no formato PZCnnn. | [optional] |
| **details** | [**Array&lt;ErrorResponseDetail&gt;**](ErrorResponseDetail.md) | Campos ou itens recusados, quando o erro aponta quais. | [optional] |
| **request_id** | **String** | Id da requisição, só nos erros 5xx. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::ErrorResponse.new(
  status_code: null,
  error: null,
  message: null,
  code: null,
  details: null,
  request_id: null
)
```

