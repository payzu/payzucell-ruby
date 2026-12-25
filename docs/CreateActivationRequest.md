# PayzuCell::CreateActivationRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. | [optional] |
| **plan_id** | **String** | ID do plano escolhido. |  |
| **area_code** | **String** | DDD do número novo. |  |
| **sim** | **Object** | Chip da linha. Em physical, vai o iccid de um chip livre no ambiente da chave. Em esim, o perfil sai do estoque. |  |
| **channel** | **String** | Meio de pagamento da ativação. Com pix, a API gera o Pix. Com balance, o saldo da carteira da empresa no ambiente da chave paga na hora. | [optional] |
| **nickname** | **String** | Apelido da linha, sem caractere de controle. Os espaços das pontas não contam no tamanho. Nulo ou texto vazio tira o apelido. | [optional] |
| **cost_center_id** | **String** | Centro de custo em que a linha entra, criado em POST /v1/costcenters no ambiente da chave. | [optional] |
| **group_id** | **String** | Grupo de linhas em que a linha entra, criado em POST /v1/lines/groups no ambiente da chave. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateActivationRequest.new(
  external_id: null,
  plan_id: null,
  area_code: null,
  sim: null,
  channel: null,
  nickname: null,
  cost_center_id: null,
  group_id: null
)
```

