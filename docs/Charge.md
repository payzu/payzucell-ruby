# PayzuCell::Charge

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da cobrança. | [optional] |
| **type** | **String** | Tipo da cobrança. | [optional] |
| **status** | **String** | Situação da cobrança. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **external_id** | **String** | external_id enviado na renovação ou na troca de plano que criou ou recebeu a cobrança; nulo nas outras. | [optional] |
| **amount** | **String** | Valor da cobrança, em reais. | [optional] |
| **automatic_top_up_pending** | **Boolean** | Indica se uma recarga automática desta cobrança aguarda confirmação. | [optional] |
| **customer** | [**AccountCompany**](AccountCompany.md) | Titular cobrado. | [optional] |
| **line** | [**ChargeLine**](ChargeLine.md) | Linha cobrada. | [optional] |
| **payments** | [**Array&lt;Payment&gt;**](Payment.md) | Pagamentos da cobrança, do mais novo ao mais antigo; vazio na lista. | [optional] |
| **due_date** | **String** | Dia de vencimento. | [optional] |
| **expires_at** | **String** | Depois disso a cobrança expira, em UTC. | [optional] |
| **paid_at** | **String** | Data e hora do pagamento em UTC; nulo enquanto a cobrança não foi paga. | [optional] |
| **created_at** | **String** | Data e hora do registro em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Charge.new(
  id: null,
  type: null,
  status: null,
  environment: null,
  external_id: null,
  amount: null,
  automatic_top_up_pending: null,
  customer: null,
  line: null,
  payments: null,
  due_date: null,
  expires_at: null,
  paid_at: null,
  created_at: null
)
```

