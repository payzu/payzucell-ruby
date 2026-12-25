# PayzuCell::LinesApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**block_line**](LinesApi.md#block_line) | **POST** /v1/lines/{lineId}/blocks | Bloquear uma linha |
| [**cancel_line**](LinesApi.md#cancel_line) | **POST** /v1/lines/{lineId}/cancellations | Cancelar uma linha |
| [**cancel_line_portability**](LinesApi.md#cancel_line_portability) | **POST** /v1/portabilities/{portabilityId}/cancellations | Cancelar a portabilidade de uma linha |
| [**change_line_plan**](LinesApi.md#change_line_plan) | **POST** /v1/lines/{lineId}/plans | Trocar o plano de uma linha |
| [**create_line_security_code**](LinesApi.md#create_line_security_code) | **POST** /v1/lines/{lineId}/security/codes | Pedir o código de segurança de uma linha |
| [**get_line**](LinesApi.md#get_line) | **GET** /v1/lines/{lineId} | Consultar uma linha |
| [**get_line_balance**](LinesApi.md#get_line_balance) | **GET** /v1/lines/{lineId}/balance | Consultar o saldo de uma linha |
| [**get_line_biometry**](LinesApi.md#get_line_biometry) | **GET** /v1/lines/{lineId}/biometry | Consultar a biometria de uma linha |
| [**get_line_consumption**](LinesApi.md#get_line_consumption) | **GET** /v1/lines/{lineId}/consumption | Consultar o consumo de uma linha |
| [**get_line_esim**](LinesApi.md#get_line_esim) | **POST** /v1/lines/{lineId}/esim/downloads | Baixar o eSIM de uma linha |
| [**get_line_portability**](LinesApi.md#get_line_portability) | **GET** /v1/lines/{lineId}/portability | Consultar a portabilidade de uma linha |
| [**list_lines**](LinesApi.md#list_lines) | **GET** /v1/lines | Listar as linhas |
| [**renew_line**](LinesApi.md#renew_line) | **POST** /v1/lines/{lineId}/renewals | Renovar ou reativar uma linha |
| [**request_line_portability**](LinesApi.md#request_line_portability) | **POST** /v1/lines/{lineId}/portabilities | Pedir a portabilidade de um número |
| [**search_lines**](LinesApi.md#search_lines) | **POST** /v1/lines/search | Buscar uma linha pelo número ou pelo ICCID |
| [**swap_line_sim**](LinesApi.md#swap_line_sim) | **POST** /v1/lines/{lineId}/sims/swaps | Trocar o chip de uma linha |
| [**unblock_line**](LinesApi.md#unblock_line) | **DELETE** /v1/lines/{lineId}/block | Desbloquear uma linha |
| [**undo_line_scheduled_cancellation**](LinesApi.md#undo_line_scheduled_cancellation) | **DELETE** /v1/lines/{lineId}/cancellation | Desfazer o cancelamento agendado de uma linha |
| [**update_line**](LinesApi.md#update_line) | **PATCH** /v1/lines/{lineId} | Alterar uma linha |


## block_line

> <LineOperation> block_line(line_id, block_line_request)

Bloquear uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
block_line_request = PayzuCell::BlockLineRequest.new({reason: 'reason_example', external_id: 'external_id_example'}) # BlockLineRequest | 

begin
  # Bloquear uma linha
  result = api_instance.block_line(line_id, block_line_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->block_line: #{e}"
end
```

#### Using the block_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> block_line_with_http_info(line_id, block_line_request)

```ruby
begin
  # Bloquear uma linha
  data, status_code, headers = api_instance.block_line_with_http_info(line_id, block_line_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->block_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **block_line_request** | [**BlockLineRequest**](BlockLineRequest.md) |  |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## cancel_line

> <LineOperation> cancel_line(line_id, cancel_line_request)

Cancelar uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
cancel_line_request = PayzuCell::CancelLineRequest.new({reason: 'reason_example', external_id: 'external_id_example'}) # CancelLineRequest | 

begin
  # Cancelar uma linha
  result = api_instance.cancel_line(line_id, cancel_line_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->cancel_line: #{e}"
end
```

#### Using the cancel_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> cancel_line_with_http_info(line_id, cancel_line_request)

```ruby
begin
  # Cancelar uma linha
  data, status_code, headers = api_instance.cancel_line_with_http_info(line_id, cancel_line_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->cancel_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **cancel_line_request** | [**CancelLineRequest**](CancelLineRequest.md) |  |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## cancel_line_portability

> <LineOperation> cancel_line_portability(portability_id, cancel_line_portability_request)

Cancelar a portabilidade de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
portability_id = 'portability_id_example' # String | ID da portabilidade, de GET /v1/lines/{lineId}/portability.
cancel_line_portability_request = PayzuCell::CancelLinePortabilityRequest.new({external_id: 'external_id_example'}) # CancelLinePortabilityRequest | 

begin
  # Cancelar a portabilidade de uma linha
  result = api_instance.cancel_line_portability(portability_id, cancel_line_portability_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->cancel_line_portability: #{e}"
end
```

#### Using the cancel_line_portability_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> cancel_line_portability_with_http_info(portability_id, cancel_line_portability_request)

```ruby
begin
  # Cancelar a portabilidade de uma linha
  data, status_code, headers = api_instance.cancel_line_portability_with_http_info(portability_id, cancel_line_portability_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->cancel_line_portability_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **portability_id** | **String** | ID da portabilidade, de GET /v1/lines/{lineId}/portability. |  |
| **cancel_line_portability_request** | [**CancelLinePortabilityRequest**](CancelLinePortabilityRequest.md) |  |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## change_line_plan

> <Charge> change_line_plan(line_id, change_line_plan_request)

Trocar o plano de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
change_line_plan_request = PayzuCell::ChangeLinePlanRequest.new({plan_id: 'plan_id_example'}) # ChangeLinePlanRequest | 

begin
  # Trocar o plano de uma linha
  result = api_instance.change_line_plan(line_id, change_line_plan_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->change_line_plan: #{e}"
end
```

#### Using the change_line_plan_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Charge>, Integer, Hash)> change_line_plan_with_http_info(line_id, change_line_plan_request)

```ruby
begin
  # Trocar o plano de uma linha
  data, status_code, headers = api_instance.change_line_plan_with_http_info(line_id, change_line_plan_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Charge>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->change_line_plan_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **change_line_plan_request** | [**ChangeLinePlanRequest**](ChangeLinePlanRequest.md) |  |  |

### Return type

[**Charge**](Charge.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_line_security_code

> <LineSecurityCode> create_line_security_code(line_id, create_line_security_code_request)

Pedir o código de segurança de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
create_line_security_code_request = PayzuCell::CreateLineSecurityCodeRequest.new({action: 'sim_swap'}) # CreateLineSecurityCodeRequest | 

begin
  # Pedir o código de segurança de uma linha
  result = api_instance.create_line_security_code(line_id, create_line_security_code_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->create_line_security_code: #{e}"
end
```

#### Using the create_line_security_code_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineSecurityCode>, Integer, Hash)> create_line_security_code_with_http_info(line_id, create_line_security_code_request)

```ruby
begin
  # Pedir o código de segurança de uma linha
  data, status_code, headers = api_instance.create_line_security_code_with_http_info(line_id, create_line_security_code_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineSecurityCode>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->create_line_security_code_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **create_line_security_code_request** | [**CreateLineSecurityCodeRequest**](CreateLineSecurityCodeRequest.md) |  |  |

### Return type

[**LineSecurityCode**](LineSecurityCode.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_line

> <Line> get_line(line_id)

Consultar uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Consultar uma linha
  result = api_instance.get_line(line_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line: #{e}"
end
```

#### Using the get_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Line>, Integer, Hash)> get_line_with_http_info(line_id)

```ruby
begin
  # Consultar uma linha
  data, status_code, headers = api_instance.get_line_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Line>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

[**Line**](Line.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_line_balance

> <LineBalance> get_line_balance(line_id)

Consultar o saldo de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Consultar o saldo de uma linha
  result = api_instance.get_line_balance(line_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_balance: #{e}"
end
```

#### Using the get_line_balance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineBalance>, Integer, Hash)> get_line_balance_with_http_info(line_id)

```ruby
begin
  # Consultar o saldo de uma linha
  data, status_code, headers = api_instance.get_line_balance_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineBalance>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_balance_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

[**LineBalance**](LineBalance.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_line_biometry

> <Biometry> get_line_biometry(line_id)

Consultar a biometria de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Consultar a biometria de uma linha
  result = api_instance.get_line_biometry(line_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_biometry: #{e}"
end
```

#### Using the get_line_biometry_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Biometry>, Integer, Hash)> get_line_biometry_with_http_info(line_id)

```ruby
begin
  # Consultar a biometria de uma linha
  data, status_code, headers = api_instance.get_line_biometry_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Biometry>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_biometry_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

[**Biometry**](Biometry.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_line_consumption

> <LineConsumption> get_line_consumption(line_id, opts)

Consultar o consumo de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
opts = {
  reference_month: 'reference_month_example' # String | Mês, como 2026-12.
}

begin
  # Consultar o consumo de uma linha
  result = api_instance.get_line_consumption(line_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_consumption: #{e}"
end
```

#### Using the get_line_consumption_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineConsumption>, Integer, Hash)> get_line_consumption_with_http_info(line_id, opts)

```ruby
begin
  # Consultar o consumo de uma linha
  data, status_code, headers = api_instance.get_line_consumption_with_http_info(line_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineConsumption>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_consumption_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **reference_month** | **String** | Mês, como 2026-12. | [optional] |

### Return type

[**LineConsumption**](LineConsumption.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_line_esim

> <LineEsim> get_line_esim(line_id, get_line_esim_request)

Baixar o eSIM de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
get_line_esim_request = PayzuCell::GetLineEsimRequest.new({security_code: 'security_code_example'}) # GetLineEsimRequest | 

begin
  # Baixar o eSIM de uma linha
  result = api_instance.get_line_esim(line_id, get_line_esim_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_esim: #{e}"
end
```

#### Using the get_line_esim_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineEsim>, Integer, Hash)> get_line_esim_with_http_info(line_id, get_line_esim_request)

```ruby
begin
  # Baixar o eSIM de uma linha
  data, status_code, headers = api_instance.get_line_esim_with_http_info(line_id, get_line_esim_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineEsim>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_esim_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **get_line_esim_request** | [**GetLineEsimRequest**](GetLineEsimRequest.md) |  |  |

### Return type

[**LineEsim**](LineEsim.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_line_portability

> <LinePortability> get_line_portability(line_id)

Consultar a portabilidade de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Consultar a portabilidade de uma linha
  result = api_instance.get_line_portability(line_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_portability: #{e}"
end
```

#### Using the get_line_portability_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LinePortability>, Integer, Hash)> get_line_portability_with_http_info(line_id)

```ruby
begin
  # Consultar a portabilidade de uma linha
  data, status_code, headers = api_instance.get_line_portability_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LinePortability>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->get_line_portability_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

[**LinePortability**](LinePortability.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_lines

> <LinePage> list_lines(opts)

Listar as linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'status_example', # String | Filtra pela situação; várias separadas por vírgula, como active,blocked.
  plan_id: 'plan_id_example', # String | Filtra pelo plano atual.
  customer_id: 'customer_id_example', # String | Filtra por titular.
  cost_center_id: 'cost_center_id_example', # String | Filtra pelo centro de custo; vários separados por vírgula. none traz as linhas sem centro de custo.
  group_id: 'group_id_example', # String | Filtra pelo grupo de linhas; vários separados por vírgula. none traz as linhas sem grupo.
  created_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas a partir deste instante, inclusive.
  created_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas até este instante, inclusive.
  activated_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Ativadas a partir deste instante, inclusive.
  activated_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Ativadas até este instante, inclusive.
  canceled_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Canceladas a partir deste instante, inclusive.
  canceled_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Canceladas até este instante, inclusive.
  sort_direction: 'asc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as linhas
  result = api_instance.list_lines(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->list_lines: #{e}"
end
```

#### Using the list_lines_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LinePage>, Integer, Hash)> list_lines_with_http_info(opts)

```ruby
begin
  # Listar as linhas
  data, status_code, headers = api_instance.list_lines_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LinePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->list_lines_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação; várias separadas por vírgula, como active,blocked. | [optional] |
| **plan_id** | **String** | Filtra pelo plano atual. | [optional] |
| **customer_id** | **String** | Filtra por titular. | [optional] |
| **cost_center_id** | **String** | Filtra pelo centro de custo; vários separados por vírgula. none traz as linhas sem centro de custo. | [optional] |
| **group_id** | **String** | Filtra pelo grupo de linhas; vários separados por vírgula. none traz as linhas sem grupo. | [optional] |
| **created_at_from** | **Time** | Criadas a partir deste instante, inclusive. | [optional] |
| **created_at_to** | **Time** | Criadas até este instante, inclusive. | [optional] |
| **activated_at_from** | **Time** | Ativadas a partir deste instante, inclusive. | [optional] |
| **activated_at_to** | **Time** | Ativadas até este instante, inclusive. | [optional] |
| **canceled_at_from** | **Time** | Canceladas a partir deste instante, inclusive. | [optional] |
| **canceled_at_to** | **Time** | Canceladas até este instante, inclusive. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**LinePage**](LinePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## renew_line

> <Charge> renew_line(line_id, renew_line_request)

Renovar ou reativar uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
renew_line_request = PayzuCell::RenewLineRequest.new # RenewLineRequest | 

begin
  # Renovar ou reativar uma linha
  result = api_instance.renew_line(line_id, renew_line_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->renew_line: #{e}"
end
```

#### Using the renew_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Charge>, Integer, Hash)> renew_line_with_http_info(line_id, renew_line_request)

```ruby
begin
  # Renovar ou reativar uma linha
  data, status_code, headers = api_instance.renew_line_with_http_info(line_id, renew_line_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Charge>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->renew_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **renew_line_request** | [**RenewLineRequest**](RenewLineRequest.md) |  |  |

### Return type

[**Charge**](Charge.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## request_line_portability

> <LineOperation> request_line_portability(line_id, request_line_portability_request)

Pedir a portabilidade de um número

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
request_line_portability_request = PayzuCell::RequestLinePortabilityRequest.new({ported_number: 'ported_number_example', donor_carrier: 'donor_carrier_example', external_id: 'external_id_example', security_code: 'security_code_example'}) # RequestLinePortabilityRequest | 

begin
  # Pedir a portabilidade de um número
  result = api_instance.request_line_portability(line_id, request_line_portability_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->request_line_portability: #{e}"
end
```

#### Using the request_line_portability_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> request_line_portability_with_http_info(line_id, request_line_portability_request)

```ruby
begin
  # Pedir a portabilidade de um número
  data, status_code, headers = api_instance.request_line_portability_with_http_info(line_id, request_line_portability_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->request_line_portability_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **request_line_portability_request** | [**RequestLinePortabilityRequest**](RequestLinePortabilityRequest.md) |  |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## search_lines

> <LinePage> search_lines(search_lines_request)

Buscar uma linha pelo número ou pelo ICCID

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
search_lines_request = PayzuCell::SearchLinesRequest.new # SearchLinesRequest | 

begin
  # Buscar uma linha pelo número ou pelo ICCID
  result = api_instance.search_lines(search_lines_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->search_lines: #{e}"
end
```

#### Using the search_lines_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LinePage>, Integer, Hash)> search_lines_with_http_info(search_lines_request)

```ruby
begin
  # Buscar uma linha pelo número ou pelo ICCID
  data, status_code, headers = api_instance.search_lines_with_http_info(search_lines_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LinePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->search_lines_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **search_lines_request** | [**SearchLinesRequest**](SearchLinesRequest.md) |  |  |

### Return type

[**LinePage**](LinePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## swap_line_sim

> <LineOperation> swap_line_sim(line_id, swap_line_sim_request)

Trocar o chip de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
swap_line_sim_request = PayzuCell::SwapLineSimRequest.new({iccid: 'iccid_example', reason: 'reason_example', external_id: 'external_id_example', security_code: 'security_code_example'}) # SwapLineSimRequest | 

begin
  # Trocar o chip de uma linha
  result = api_instance.swap_line_sim(line_id, swap_line_sim_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->swap_line_sim: #{e}"
end
```

#### Using the swap_line_sim_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> swap_line_sim_with_http_info(line_id, swap_line_sim_request)

```ruby
begin
  # Trocar o chip de uma linha
  data, status_code, headers = api_instance.swap_line_sim_with_http_info(line_id, swap_line_sim_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->swap_line_sim_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **swap_line_sim_request** | [**SwapLineSimRequest**](SwapLineSimRequest.md) |  |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## unblock_line

> <LineOperation> unblock_line(line_id)

Desbloquear uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Desbloquear uma linha
  result = api_instance.unblock_line(line_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->unblock_line: #{e}"
end
```

#### Using the unblock_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineOperation>, Integer, Hash)> unblock_line_with_http_info(line_id)

```ruby
begin
  # Desbloquear uma linha
  data, status_code, headers = api_instance.unblock_line_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineOperation>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->unblock_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

[**LineOperation**](LineOperation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## undo_line_scheduled_cancellation

> undo_line_scheduled_cancellation(line_id)

Desfazer o cancelamento agendado de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.

begin
  # Desfazer o cancelamento agendado de uma linha
  api_instance.undo_line_scheduled_cancellation(line_id)
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->undo_line_scheduled_cancellation: #{e}"
end
```

#### Using the undo_line_scheduled_cancellation_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> undo_line_scheduled_cancellation_with_http_info(line_id)

```ruby
begin
  # Desfazer o cancelamento agendado de uma linha
  data, status_code, headers = api_instance.undo_line_scheduled_cancellation_with_http_info(line_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->undo_line_scheduled_cancellation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |

### Return type

nil (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_line

> <Line> update_line(line_id, update_line_request)

Alterar uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LinesApi.new
line_id = 'line_id_example' # String | ID da linha.
update_line_request = PayzuCell::UpdateLineRequest.new # UpdateLineRequest | 

begin
  # Alterar uma linha
  result = api_instance.update_line(line_id, update_line_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->update_line: #{e}"
end
```

#### Using the update_line_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Line>, Integer, Hash)> update_line_with_http_info(line_id, update_line_request)

```ruby
begin
  # Alterar uma linha
  data, status_code, headers = api_instance.update_line_with_http_info(line_id, update_line_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Line>
rescue PayzuCell::ApiError => e
  puts "Error when calling LinesApi->update_line_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **update_line_request** | [**UpdateLineRequest**](UpdateLineRequest.md) |  |  |

### Return type

[**Line**](Line.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

