# PayzuCell::LineGroup

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do grupo de linhas. | [optional] |
| **name** | **String** | Nome do grupo. | [optional] |
| **color** | **String** | Cor do grupo no painel. | [optional] |
| **created_at** | **String** | Criação do grupo em UTC. | [optional] |
| **updated_at** | **String** | Última alteração do grupo em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineGroup.new(
  id: null,
  name: null,
  color: null,
  created_at: null,
  updated_at: null
)
```

