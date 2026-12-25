# PayzuCell::TasksApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_task**](TasksApi.md#get_task) | **GET** /v1/tasks/{taskId} | Consultar uma tarefa |
| [**list_task_results**](TasksApi.md#list_task_results) | **GET** /v1/tasks/{taskId}/results | Listar os resultados de uma tarefa |


## get_task

> <Task> get_task(task_id)

Consultar uma tarefa

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::TasksApi.new
task_id = 'task_id_example' # String | ID da tarefa.

begin
  # Consultar uma tarefa
  result = api_instance.get_task(task_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling TasksApi->get_task: #{e}"
end
```

#### Using the get_task_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Task>, Integer, Hash)> get_task_with_http_info(task_id)

```ruby
begin
  # Consultar uma tarefa
  data, status_code, headers = api_instance.get_task_with_http_info(task_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Task>
rescue PayzuCell::ApiError => e
  puts "Error when calling TasksApi->get_task_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **task_id** | **String** | ID da tarefa. |  |

### Return type

[**Task**](Task.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_task_results

> <TaskResultPage> list_task_results(task_id, opts)

Listar os resultados de uma tarefa

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::TasksApi.new
task_id = 'task_id_example' # String | ID da tarefa.
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'status_example', # String | Filtra pela situação do item; várias separadas por vírgula, como failed,interrupted.
  sort_direction: 'asc' # String | Ordem por position. Sem o parâmetro, vale desc, do último item enviado para o primeiro. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar os resultados de uma tarefa
  result = api_instance.list_task_results(task_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling TasksApi->list_task_results: #{e}"
end
```

#### Using the list_task_results_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaskResultPage>, Integer, Hash)> list_task_results_with_http_info(task_id, opts)

```ruby
begin
  # Listar os resultados de uma tarefa
  data, status_code, headers = api_instance.list_task_results_with_http_info(task_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaskResultPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling TasksApi->list_task_results_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **task_id** | **String** | ID da tarefa. |  |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação do item; várias separadas por vírgula, como failed,interrupted. | [optional] |
| **sort_direction** | **String** | Ordem por position. Sem o parâmetro, vale desc, do último item enviado para o primeiro. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**TaskResultPage**](TaskResultPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

