# PayzuCell para Ruby

SDK oficial da API PayzuCell: planos, linhas, eSIM, portabilidade, cobranças, faturas, carteira e webhooks.

IA: leia o [AGENTS.md](https://github.com/payzu/payzucell-ruby/blob/main/AGENTS.md).

## Instalação

```bash
gem install payzucell
```

Ruby 3.0 ou superior.

## Primeira chamada

```ruby
require 'payzucell'

PayzuCell.configure do |config|
  config.host = 'api.payzucell.com.br'
  config.server_index = nil
  config.access_token = ENV.fetch('PAYZUCELL_TOKEN')
end

plans = PayzuCell::PlansApi.new.list_plans

plans.items.each { |plan| puts "#{plan.id} #{plan.name} #{plan.price}" }
```

Valores são textos em reais, com duas casas: `"50.00"`.

## Ambientes

| Ambiente | Endereço |
|---|---|
| Produção | `https://api.payzucell.com.br` |

O endereço é um só. A chave de teste não cobra nem ativa linha de verdade: nela, o Pix é simulado.

## Erros

```ruby
begin
  # chamada
rescue PayzuCell::ApiError => error
  body = JSON.parse(error.response_body)
  warn "#{error.code} #{body['code']}"
end
```

Decida pelo código, que não muda, e não pela mensagem.

## Classes

`AccountApi`, `PlansApi`, `ActivationsApi`, `LinesApi`, `ChargesApi`, `InvoicesApi`, `WalletApi`, `CostCentersApi`, `LineGroupsApi`, `TasksApi`, `WebhooksApi`, `StatusApi`.

As operações e os campos de cada uma estão em [docs](https://github.com/payzu/payzucell-ruby/tree/main/docs).

## Documentação

[docs.payzucell.com.br](https://docs.payzucell.com.br)

## Licença

MIT
