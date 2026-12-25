# PayzuCell::PaymentPix

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **emv** | **String** | Pix copia e cola; nulo depois que o pagamento deixa de estar pendente. | [optional] |
| **qr_code_url** | **String** | Imagem PNG do QR code do Pix em GET /v1/payments/{paymentId}/qrcode, com a mesma chave; nula depois que o pagamento deixa de estar pendente. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::PaymentPix.new(
  emv: null,
  qr_code_url: null
)
```

