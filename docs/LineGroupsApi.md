# PayzuCell::LineGroupsApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_line_group**](LineGroupsApi.md#create_line_group) | **POST** /v1/lines/groups | Criar um grupo de linhas |
| [**get_line_group**](LineGroupsApi.md#get_line_group) | **GET** /v1/lines/groups/{groupId} | Consultar um grupo de linhas |
| [**list_line_groups**](LineGroupsApi.md#list_line_groups) | **GET** /v1/lines/groups | Listar os grupos de linhas |
| [**remove_line_group**](LineGroupsApi.md#remove_line_group) | **DELETE** /v1/lines/groups/{groupId} | Remover um grupo de linhas |
| [**update_line_group**](LineGroupsApi.md#update_line_group) | **PATCH** /v1/lines/groups/{groupId} | Alterar um grupo de linhas |


## create_line_group

> <LineGroup> create_line_group(create_line_group_request)

Criar um grupo de linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LineGroupsApi.new
create_line_group_request = PayzuCell::CreateLineGroupRequest.new({name: 'name_example'}) # CreateLineGroupRequest | 

begin
  # Criar um grupo de linhas
  result = api_instance.create_line_group(create_line_group_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->create_line_group: #{e}"
end
```

#### Using the create_line_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineGroup>, Integer, Hash)> create_line_group_with_http_info(create_line_group_request)

```ruby
begin
  # Criar um grupo de linhas
  data, status_code, headers = api_instance.create_line_group_with_http_info(create_line_group_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineGroup>
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->create_line_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_line_group_request** | [**CreateLineGroupRequest**](CreateLineGroupRequest.md) |  |  |

### Return type

[**LineGroup**](LineGroup.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_line_group

> <LineGroup> get_line_group(group_id)

Consultar um grupo de linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LineGroupsApi.new
group_id = 'group_id_example' # String | ID do grupo de linhas.

begin
  # Consultar um grupo de linhas
  result = api_instance.get_line_group(group_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->get_line_group: #{e}"
end
```

#### Using the get_line_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineGroup>, Integer, Hash)> get_line_group_with_http_info(group_id)

```ruby
begin
  # Consultar um grupo de linhas
  data, status_code, headers = api_instance.get_line_group_with_http_info(group_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineGroup>
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->get_line_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **group_id** | **String** | ID do grupo de linhas. |  |

### Return type

[**LineGroup**](LineGroup.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_line_groups

> <LineGroupPage> list_line_groups(opts)

Listar os grupos de linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LineGroupsApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'asc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar os grupos de linhas
  result = api_instance.list_line_groups(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->list_line_groups: #{e}"
end
```

#### Using the list_line_groups_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineGroupPage>, Integer, Hash)> list_line_groups_with_http_info(opts)

```ruby
begin
  # Listar os grupos de linhas
  data, status_code, headers = api_instance.list_line_groups_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineGroupPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->list_line_groups_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc, do mais novo para o mais antigo. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**LineGroupPage**](LineGroupPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## remove_line_group

> remove_line_group(group_id)

Remover um grupo de linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LineGroupsApi.new
group_id = 'group_id_example' # String | ID do grupo de linhas.

begin
  # Remover um grupo de linhas
  api_instance.remove_line_group(group_id)
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->remove_line_group: #{e}"
end
```

#### Using the remove_line_group_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> remove_line_group_with_http_info(group_id)

```ruby
begin
  # Remover um grupo de linhas
  data, status_code, headers = api_instance.remove_line_group_with_http_info(group_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->remove_line_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **group_id** | **String** | ID do grupo de linhas. |  |

### Return type

nil (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_line_group

> <LineGroup> update_line_group(group_id, update_line_group_request)

Alterar um grupo de linhas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::LineGroupsApi.new
group_id = 'group_id_example' # String | ID do grupo de linhas.
update_line_group_request = PayzuCell::UpdateLineGroupRequest.new # UpdateLineGroupRequest | 

begin
  # Alterar um grupo de linhas
  result = api_instance.update_line_group(group_id, update_line_group_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->update_line_group: #{e}"
end
```

#### Using the update_line_group_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<LineGroup>, Integer, Hash)> update_line_group_with_http_info(group_id, update_line_group_request)

```ruby
begin
  # Alterar um grupo de linhas
  data, status_code, headers = api_instance.update_line_group_with_http_info(group_id, update_line_group_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <LineGroup>
rescue PayzuCell::ApiError => e
  puts "Error when calling LineGroupsApi->update_line_group_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **group_id** | **String** | ID do grupo de linhas. |  |
| **update_line_group_request** | [**UpdateLineGroupRequest**](UpdateLineGroupRequest.md) |  |  |

### Return type

[**LineGroup**](LineGroup.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

