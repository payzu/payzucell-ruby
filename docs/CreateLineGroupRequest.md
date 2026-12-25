# PayzuCell::CreateLineGroupRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome do grupo, único entre os ativos do ambiente. |  |
| **color** | **String** | Cor do grupo no painel. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateLineGroupRequest.new(
  name: null,
  color: null
)
```

