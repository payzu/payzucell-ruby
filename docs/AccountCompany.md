# PayzuCell::AccountCompany

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da sua empresa no PayzuCell. | [optional] |
| **name** | **String** | Nome da pessoa no CPF ou razão social no CNPJ. | [optional] |
| **document** | **String** | CPF ou CNPJ sem máscara; CNPJ alfanumérico com letras em maiúscula. | [optional] |
| **document_type** | **String** | Tipo do documento. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::AccountCompany.new(
  id: null,
  name: null,
  document: null,
  document_type: null
)
```

