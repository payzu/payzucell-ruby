# PayzuCell::UpdateLineGroupRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Nome do grupo, único entre os ativos do ambiente. | [optional] |
| **color** | **String** | Cor do grupo no painel. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::UpdateLineGroupRequest.new(
  name: null,
  color: null
)
```

