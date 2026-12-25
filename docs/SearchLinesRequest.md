# PayzuCell::SearchLinesRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem da lista. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |
| **msisdn** | **String** | Número inteiro da linha, com 55 e DDD. | [optional] |
| **iccid** | **String** | ICCID inteiro do chip. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::SearchLinesRequest.new(
  cursor: null,
  limit: null,
  sort_direction: null,
  msisdn: null,
  iccid: null
)
```

