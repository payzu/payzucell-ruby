# PayzuCell::WalletApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_wallet_top_up**](WalletApi.md#create_wallet_top_up) | **POST** /v1/wallet/topups | Recarregar a carteira por Pix |
| [**get_wallet**](WalletApi.md#get_wallet) | **GET** /v1/wallet | Consultar o saldo da carteira |
| [**list_wallet_entries**](WalletApi.md#list_wallet_entries) | **GET** /v1/wallet/entries | Listar o extrato da carteira |
| [**simulate_wallet_top_up_payment**](WalletApi.md#simulate_wallet_top_up_payment) | **POST** /v1/wallet/topups/{topUpId}/simulations | Simular o pagamento de uma recarga da carteira |


## create_wallet_top_up

> <WalletTopUp> create_wallet_top_up(create_wallet_top_up_request)

Recarregar a carteira por Pix

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WalletApi.new
create_wallet_top_up_request = PayzuCell::CreateWalletTopUpRequest.new({amount: 'amount_example'}) # CreateWalletTopUpRequest | 

begin
  # Recarregar a carteira por Pix
  result = api_instance.create_wallet_top_up(create_wallet_top_up_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->create_wallet_top_up: #{e}"
end
```

#### Using the create_wallet_top_up_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WalletTopUp>, Integer, Hash)> create_wallet_top_up_with_http_info(create_wallet_top_up_request)

```ruby
begin
  # Recarregar a carteira por Pix
  data, status_code, headers = api_instance.create_wallet_top_up_with_http_info(create_wallet_top_up_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WalletTopUp>
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->create_wallet_top_up_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_wallet_top_up_request** | [**CreateWalletTopUpRequest**](CreateWalletTopUpRequest.md) |  |  |

### Return type

[**WalletTopUp**](WalletTopUp.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_wallet

> <Wallet> get_wallet

Consultar o saldo da carteira

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WalletApi.new

begin
  # Consultar o saldo da carteira
  result = api_instance.get_wallet
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->get_wallet: #{e}"
end
```

#### Using the get_wallet_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Wallet>, Integer, Hash)> get_wallet_with_http_info

```ruby
begin
  # Consultar o saldo da carteira
  data, status_code, headers = api_instance.get_wallet_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Wallet>
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->get_wallet_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Wallet**](Wallet.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_wallet_entries

> <WalletEntryPage> list_wallet_entries(opts)

Listar o extrato da carteira

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WalletApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'asc' # String | Ordem da lista. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar o extrato da carteira
  result = api_instance.list_wallet_entries(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->list_wallet_entries: #{e}"
end
```

#### Using the list_wallet_entries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WalletEntryPage>, Integer, Hash)> list_wallet_entries_with_http_info(opts)

```ruby
begin
  # Listar o extrato da carteira
  data, status_code, headers = api_instance.list_wallet_entries_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WalletEntryPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->list_wallet_entries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem da lista. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**WalletEntryPage**](WalletEntryPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## simulate_wallet_top_up_payment

> <WalletTopUp> simulate_wallet_top_up_payment(top_up_id)

Simular o pagamento de uma recarga da carteira

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WalletApi.new
top_up_id = 'top_up_id_example' # String | ID da recarga.

begin
  # Simular o pagamento de uma recarga da carteira
  result = api_instance.simulate_wallet_top_up_payment(top_up_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->simulate_wallet_top_up_payment: #{e}"
end
```

#### Using the simulate_wallet_top_up_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WalletTopUp>, Integer, Hash)> simulate_wallet_top_up_payment_with_http_info(top_up_id)

```ruby
begin
  # Simular o pagamento de uma recarga da carteira
  data, status_code, headers = api_instance.simulate_wallet_top_up_payment_with_http_info(top_up_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WalletTopUp>
rescue PayzuCell::ApiError => e
  puts "Error when calling WalletApi->simulate_wallet_top_up_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **top_up_id** | **String** | ID da recarga. |  |

### Return type

[**WalletTopUp**](WalletTopUp.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

