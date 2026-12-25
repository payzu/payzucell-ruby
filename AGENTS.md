# PayzuCell for Ruby: guide for AI agents

Official Ruby SDK for the PayzuCell API: mobile lines, plans, SIMs and eSIMs, portability, charges, invoices, wallet and webhooks. It runs on a server: the key never goes to a browser or an app.

## Install

```bash
gem install payzucell
```

Ruby 3.0 or later.

## First call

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

- Key: environment variable `PAYZUCELL_TOKEN`. Never write it in the code.
- Production: `https://api.payzucell.com.br`

## Rules

1. **The key decides the environment.** `environment` is `test` or `live`. IDs belong to one environment: a plan or line of the test key does not exist for the live key.
2. **Amounts are text** in BRL with two decimals: `"50.00"`. Phone numbers carry 55 and the area code: `5511987654321`.
3. **Send one `external_id` per request**, up to 64 characters. When repeating the same request, send the same value and the same body: nothing is bought twice.
4. **Accepted is not done.** Actions on a line return `pending`. Read the line before saying that it is finished.
5. **Cancelling now is final.** Offer the end of the cycle first: it can be undone.
6. **Check the signature of every webhook** before trusting it, on the raw body: https://docs.payzucell.com.br/docs/cell/assinatura-dos-webhooks.md
7. **Lists have pages.** Send `next_cursor` as `cursor` until it is `null`.

## Classes

`AccountApi`, `PlansApi`, `ActivationsApi`, `LinesApi`, `ChargesApi`, `InvoicesApi`, `WalletApi`, `CostCentersApi`, `LineGroupsApi`, `TasksApi`, `WebhooksApi`, `StatusApi`. The folder `docs` has every operation and field.

## Errors

```ruby
begin
  # chamada
rescue PayzuCell::ApiError => error
  body = JSON.parse(error.response_body)
  warn "#{error.code} #{body['code']}"
end
```

Decide by `code`, not by the message. Support: https://docs.payzucell.com.br

| Code | What to do |
|---|---|
| `PZC001` | Fix the fields listed in `details`. |
| `PZC004` | This `external_id` was used with other data. For a new request, use a new one. |
| `PZC005` | Wait before calling again. |
| `PZC010` | The key is missing, wrong or revoked. |
| `PZC200` | The current state does not allow it. Read the line again. |
| `PZC201` | Another action is running on this line. Wait for it to finish. |
| `PZC305` | Not enough balance. Use Pix or a top-up. |
| `PZC901` | The carrier did not answer. Read the state before repeating. |

## Read more

- Documentation: https://docs.payzucell.com.br/docs/cell/sobre

## Working on this code

- Everything is generated from the public OpenAPI. Do not edit it.
- This repository receives one release at a time and does not take issues or pull requests.
