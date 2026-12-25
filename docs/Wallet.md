# PayzuCell::Wallet

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **balance** | **String** | Saldo disponível da carteira da empresa no ambiente da chave; 0.00 antes do primeiro crédito. | [optional] |
| **balance_cap** | **String** | Saldo máximo da carteira. A recarga que levaria o saldo acima dele é recusada. | [optional] |
| **debit_blocked** | **Boolean** | Indica se uma recarga estornada pelo provedor de pagamento travou o saldo. Travado, o saldo não paga cobranças nem aceita recarga nova até o atendimento liberar. | [optional] |
| **top_up_limits** | [**WalletTopUpLimits**](WalletTopUpLimits.md) | Valores aceitos numa recarga. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Wallet.new(
  environment: null,
  balance: null,
  balance_cap: null,
  debit_blocked: null,
  top_up_limits: null
)
```

