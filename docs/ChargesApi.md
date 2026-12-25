# PayzuCell::ChargesApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_charge**](ChargesApi.md#get_charge) | **GET** /v1/charges/{chargeId} | Consultar uma cobrança |
| [**get_payment_qr_code**](ChargesApi.md#get_payment_qr_code) | **GET** /v1/payments/{paymentId}/qrcode | Baixar o QR code de um Pix |
| [**list_charges**](ChargesApi.md#list_charges) | **GET** /v1/charges | Listar as cobranças |
| [**reissue_charge**](ChargesApi.md#reissue_charge) | **POST** /v1/charges/{chargeId}/payments | Gerar o pagamento de uma cobrança |
| [**simulate_charge_payment**](ChargesApi.md#simulate_charge_payment) | **POST** /v1/charges/{chargeId}/simulations | Simular o pagamento de uma cobrança |


## get_charge

> <Charge> get_charge(charge_id)

Consultar uma cobrança

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ChargesApi.new
charge_id = 'charge_id_example' # String | ID da cobrança.

begin
  # Consultar uma cobrança
  result = api_instance.get_charge(charge_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->get_charge: #{e}"
end
```

#### Using the get_charge_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Charge>, Integer, Hash)> get_charge_with_http_info(charge_id)

```ruby
begin
  # Consultar uma cobrança
  data, status_code, headers = api_instance.get_charge_with_http_info(charge_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Charge>
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->get_charge_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **charge_id** | **String** | ID da cobrança. |  |

### Return type

[**Charge**](Charge.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_payment_qr_code

> File get_payment_qr_code(payment_id)

Baixar o QR code de um Pix

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ChargesApi.new
payment_id = 'payment_id_example' # String | ID do pagamento.

begin
  # Baixar o QR code de um Pix
  result = api_instance.get_payment_qr_code(payment_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->get_payment_qr_code: #{e}"
end
```

#### Using the get_payment_qr_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> get_payment_qr_code_with_http_info(payment_id)

```ruby
begin
  # Baixar o QR code de um Pix
  data, status_code, headers = api_instance.get_payment_qr_code_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->get_payment_qr_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | ID do pagamento. |  |

### Return type

**File**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: image/png, application/json


## list_charges

> <ChargePage> list_charges(opts)

Listar as cobranças

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ChargesApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'pending', # String | Situação da cobrança.
  line_id: 'line_id_example', # String | Filtra pela linha.
  customer_id: 'customer_id_example', # String | Filtra pelo titular.
  sort_direction: 'asc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as cobranças
  result = api_instance.list_charges(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->list_charges: #{e}"
end
```

#### Using the list_charges_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ChargePage>, Integer, Hash)> list_charges_with_http_info(opts)

```ruby
begin
  # Listar as cobranças
  data, status_code, headers = api_instance.list_charges_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ChargePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->list_charges_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Situação da cobrança. | [optional] |
| **line_id** | **String** | Filtra pela linha. | [optional] |
| **customer_id** | **String** | Filtra pelo titular. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**ChargePage**](ChargePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## reissue_charge

> <Payment> reissue_charge(charge_id, renew_line_request)

Gerar o pagamento de uma cobrança

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ChargesApi.new
charge_id = 'charge_id_example' # String | ID da cobrança.
renew_line_request = PayzuCell::RenewLineRequest.new # RenewLineRequest | 

begin
  # Gerar o pagamento de uma cobrança
  result = api_instance.reissue_charge(charge_id, renew_line_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->reissue_charge: #{e}"
end
```

#### Using the reissue_charge_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Payment>, Integer, Hash)> reissue_charge_with_http_info(charge_id, renew_line_request)

```ruby
begin
  # Gerar o pagamento de uma cobrança
  data, status_code, headers = api_instance.reissue_charge_with_http_info(charge_id, renew_line_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Payment>
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->reissue_charge_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **charge_id** | **String** | ID da cobrança. |  |
| **renew_line_request** | [**RenewLineRequest**](RenewLineRequest.md) |  |  |

### Return type

[**Payment**](Payment.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## simulate_charge_payment

> <Charge> simulate_charge_payment(charge_id)

Simular o pagamento de uma cobrança

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ChargesApi.new
charge_id = 'charge_id_example' # String | ID da cobrança.

begin
  # Simular o pagamento de uma cobrança
  result = api_instance.simulate_charge_payment(charge_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->simulate_charge_payment: #{e}"
end
```

#### Using the simulate_charge_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Charge>, Integer, Hash)> simulate_charge_payment_with_http_info(charge_id)

```ruby
begin
  # Simular o pagamento de uma cobrança
  data, status_code, headers = api_instance.simulate_charge_payment_with_http_info(charge_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Charge>
rescue PayzuCell::ApiError => e
  puts "Error when calling ChargesApi->simulate_charge_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **charge_id** | **String** | ID da cobrança. |  |

### Return type

[**Charge**](Charge.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

