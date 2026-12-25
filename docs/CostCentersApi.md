# PayzuCell::CostCentersApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_cost_center**](CostCentersApi.md#create_cost_center) | **POST** /v1/costcenters | Criar um centro de custo |
| [**get_cost_center**](CostCentersApi.md#get_cost_center) | **GET** /v1/costcenters/{costCenterId} | Consultar um centro de custo |
| [**list_cost_centers**](CostCentersApi.md#list_cost_centers) | **GET** /v1/costcenters | Listar os centros de custo |
| [**remove_cost_center**](CostCentersApi.md#remove_cost_center) | **DELETE** /v1/costcenters/{costCenterId} | Remover um centro de custo |
| [**update_cost_center**](CostCentersApi.md#update_cost_center) | **PATCH** /v1/costcenters/{costCenterId} | Alterar um centro de custo |
| [**update_lines_cost_center**](CostCentersApi.md#update_lines_cost_center) | **POST** /v1/lines/costcenters/batches | Trocar o centro de custo de várias linhas |


## create_cost_center

> <CostCenter> create_cost_center(create_cost_center_request)

Criar um centro de custo

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
create_cost_center_request = PayzuCell::CreateCostCenterRequest.new({name: 'name_example'}) # CreateCostCenterRequest | 

begin
  # Criar um centro de custo
  result = api_instance.create_cost_center(create_cost_center_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->create_cost_center: #{e}"
end
```

#### Using the create_cost_center_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CostCenter>, Integer, Hash)> create_cost_center_with_http_info(create_cost_center_request)

```ruby
begin
  # Criar um centro de custo
  data, status_code, headers = api_instance.create_cost_center_with_http_info(create_cost_center_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CostCenter>
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->create_cost_center_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_cost_center_request** | [**CreateCostCenterRequest**](CreateCostCenterRequest.md) |  |  |

### Return type

[**CostCenter**](CostCenter.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_cost_center

> <CostCenter> get_cost_center(cost_center_id)

Consultar um centro de custo

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
cost_center_id = 'cost_center_id_example' # String | ID do centro de custo.

begin
  # Consultar um centro de custo
  result = api_instance.get_cost_center(cost_center_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->get_cost_center: #{e}"
end
```

#### Using the get_cost_center_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CostCenter>, Integer, Hash)> get_cost_center_with_http_info(cost_center_id)

```ruby
begin
  # Consultar um centro de custo
  data, status_code, headers = api_instance.get_cost_center_with_http_info(cost_center_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CostCenter>
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->get_cost_center_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cost_center_id** | **String** | ID do centro de custo. |  |

### Return type

[**CostCenter**](CostCenter.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_cost_centers

> <CostCenterPage> list_cost_centers(opts)

Listar os centros de custo

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'asc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar os centros de custo
  result = api_instance.list_cost_centers(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->list_cost_centers: #{e}"
end
```

#### Using the list_cost_centers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CostCenterPage>, Integer, Hash)> list_cost_centers_with_http_info(opts)

```ruby
begin
  # Listar os centros de custo
  data, status_code, headers = api_instance.list_cost_centers_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CostCenterPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->list_cost_centers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**CostCenterPage**](CostCenterPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## remove_cost_center

> remove_cost_center(cost_center_id, opts)

Remover um centro de custo

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
cost_center_id = 'cost_center_id_example' # String | ID do centro de custo.
opts = {
  replacement_cost_center_id: 'replacement_cost_center_id_example' # String | ID do centro de custo que recebe as linhas.
}

begin
  # Remover um centro de custo
  api_instance.remove_cost_center(cost_center_id, opts)
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->remove_cost_center: #{e}"
end
```

#### Using the remove_cost_center_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> remove_cost_center_with_http_info(cost_center_id, opts)

```ruby
begin
  # Remover um centro de custo
  data, status_code, headers = api_instance.remove_cost_center_with_http_info(cost_center_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->remove_cost_center_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cost_center_id** | **String** | ID do centro de custo. |  |
| **replacement_cost_center_id** | **String** | ID do centro de custo que recebe as linhas. | [optional] |

### Return type

nil (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_cost_center

> <CostCenter> update_cost_center(cost_center_id, update_cost_center_request)

Alterar um centro de custo

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
cost_center_id = 'cost_center_id_example' # String | ID do centro de custo.
update_cost_center_request = PayzuCell::UpdateCostCenterRequest.new # UpdateCostCenterRequest | 

begin
  # Alterar um centro de custo
  result = api_instance.update_cost_center(cost_center_id, update_cost_center_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->update_cost_center: #{e}"
end
```

#### Using the update_cost_center_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CostCenter>, Integer, Hash)> update_cost_center_with_http_info(cost_center_id, update_cost_center_request)

```ruby
begin
  # Alterar um centro de custo
  data, status_code, headers = api_instance.update_cost_center_with_http_info(cost_center_id, update_cost_center_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CostCenter>
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->update_cost_center_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cost_center_id** | **String** | ID do centro de custo. |  |
| **update_cost_center_request** | [**UpdateCostCenterRequest**](UpdateCostCenterRequest.md) |  |  |

### Return type

[**CostCenter**](CostCenter.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_lines_cost_center

> <Task> update_lines_cost_center(update_lines_cost_center_request)

Trocar o centro de custo de várias linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::CostCentersApi.new
update_lines_cost_center_request = PayzuCell::UpdateLinesCostCenterRequest.new({cost_center_id: 'cost_center_id_example', items: [PayzuCell::UpdateLinesCostCenterRequestItem.new({line_id: 'line_id_example'})], external_id: 'external_id_example'}) # UpdateLinesCostCenterRequest | 

begin
  # Trocar o centro de custo de várias linhas
  result = api_instance.update_lines_cost_center(update_lines_cost_center_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->update_lines_cost_center: #{e}"
end
```

#### Using the update_lines_cost_center_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Task>, Integer, Hash)> update_lines_cost_center_with_http_info(update_lines_cost_center_request)

```ruby
begin
  # Trocar o centro de custo de várias linhas
  data, status_code, headers = api_instance.update_lines_cost_center_with_http_info(update_lines_cost_center_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Task>
rescue PayzuCell::ApiError => e
  puts "Error when calling CostCentersApi->update_lines_cost_center_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **update_lines_cost_center_request** | [**UpdateLinesCostCenterRequest**](UpdateLinesCostCenterRequest.md) |  |  |

### Return type

[**Task**](Task.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

