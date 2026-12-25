# PayzuCell::Invoice

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da fatura. | [optional] |
| **status** | **String** | Situação da fatura pelas cobranças dela agora. Em open, alguma cobrança do total segue pendente. Em paid, todas estão pagas. Em unpaid, nenhuma segue pendente, e alguma expirou ou foi cancelada sem pagamento. | [optional] |
| **overdue** | **Boolean** | true quando alguma cobrança do total segue pendente depois do vencimento. | [optional] |
| **reference_month** | **String** | Mês de referência, YYYY-MM. | [optional] |
| **amount** | **String** | Total da fatura, congelado no fechamento. Soma as cobranças do mês pendentes ou pagas naquele momento. | [optional] |
| **line_count** | **Integer** | Linhas com cobrança no mês. | [optional] |
| **charge_count** | **Integer** | Cobranças que entram no total. | [optional] |
| **period** | [**InvoicePeriod**](InvoicePeriod.md) | Janela de emissão das cobranças da fatura, com from incluído e to excluído. | [optional] |
| **items** | [**Array&lt;InvoiceItem&gt;**](InvoiceItem.md) | Itens do total, um por tipo de cobrança, na ordem ativação, renovação, reativação e troca de plano. | [optional] |
| **created_at** | **String** | Fechamento da fatura em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Invoice.new(
  id: null,
  status: null,
  overdue: null,
  reference_month: null,
  amount: null,
  line_count: null,
  charge_count: null,
  period: null,
  items: null,
  created_at: null
)
```

