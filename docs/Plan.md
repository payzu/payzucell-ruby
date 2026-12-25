# PayzuCell::Plan

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador do plano. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **name** | **String** | Nome comercial do plano. | [optional] |
| **description** | **String** | Texto de venda do plano; nulo enquanto não informado. | [optional] |
| **price** | **String** | Preço mensal do plano, em reais. | [optional] |
| **featured** | **Boolean** | Plano em destaque na vitrine. | [optional] |
| **data_bytes** | **Integer** | Franquia de dados em bytes, com 1 GB &#x3D; 1.073.741.824 bytes; nula quando a operadora não informa. | [optional] |
| **voice_seconds** | **Integer** | Franquia de voz em segundos; nula quando a operadora não informa. | [optional] |
| **sms_count** | **Integer** | SMS do plano; nulo quando a operadora não informa. | [optional] |
| **highlights** | **Array&lt;String&gt;** | Vantagens do plano, na ordem em que aparecem na vitrine. | [optional] |
| **details** | **Array&lt;String&gt;** | Condições do plano em frases completas, na ordem em que aparecem na ficha. | [optional] |
| **image_url** | **String** | Imagem do plano na vitrine; nula enquanto não informada. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Plan.new(
  id: null,
  environment: null,
  name: null,
  description: null,
  price: null,
  featured: null,
  data_bytes: null,
  voice_seconds: null,
  sms_count: null,
  highlights: null,
  details: null,
  image_url: null
)
```

