# PayzuCell::InvoiceLine

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **nickname** | **String** | Apelido da linha no fechamento. | [optional] |
| **amount** | **String** | Soma das cobranças da linha que entram no total. | [optional] |
| **line** | [**ChargeLine**](ChargeLine.md) | Linha, com o número e a situação do fechamento. | [optional] |
| **customer** | [**AccountCompany**](AccountCompany.md) | Titular da linha no fechamento. | [optional] |
| **cost_center** | [**LineCostCenter**](LineCostCenter.md) | Centro de custo da linha no fechamento; nulo sem centro de custo. | [optional] |
| **group** | [**LineGroupReference**](LineGroupReference.md) | Grupo da linha no fechamento; nulo sem grupo. | [optional] |
| **charges** | [**Array&lt;InvoiceLineCharge&gt;**](InvoiceLineCharge.md) | Cobranças da linha no mês, da mais antiga para a mais nova. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoiceLine.new(
  nickname: null,
  amount: null,
  line: null,
  customer: null,
  cost_center: null,
  group: null,
  charges: null
)
```

