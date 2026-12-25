# PayzuCell::WebhooksApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_webhook**](WebhooksApi.md#create_webhook) | **POST** /v1/webhooks | Criar um webhook |
| [**get_attempt**](WebhooksApi.md#get_attempt) | **GET** /v1/webhooks/deliveries/attempts/{attemptId} | Consultar uma tentativa |
| [**get_delivery**](WebhooksApi.md#get_delivery) | **GET** /v1/webhooks/deliveries/{deliveryId} | Consultar uma entrega |
| [**get_webhook**](WebhooksApi.md#get_webhook) | **GET** /v1/webhooks/{webhookId} | Consultar um webhook |
| [**list_attempts**](WebhooksApi.md#list_attempts) | **GET** /v1/webhooks/deliveries/attempts | Listar as tentativas |
| [**list_deliveries**](WebhooksApi.md#list_deliveries) | **GET** /v1/webhooks/deliveries | Listar as entregas |
| [**list_delivery_attempts**](WebhooksApi.md#list_delivery_attempts) | **GET** /v1/webhooks/deliveries/{deliveryId}/attempts | Listar as tentativas de uma entrega |
| [**list_webhook_attempts**](WebhooksApi.md#list_webhook_attempts) | **GET** /v1/webhooks/{webhookId}/deliveries/attempts | Listar as tentativas de um webhook |
| [**list_webhook_deliveries**](WebhooksApi.md#list_webhook_deliveries) | **GET** /v1/webhooks/{webhookId}/deliveries | Listar as entregas de um webhook |
| [**list_webhooks**](WebhooksApi.md#list_webhooks) | **GET** /v1/webhooks | Listar os webhooks |
| [**remove_webhook**](WebhooksApi.md#remove_webhook) | **DELETE** /v1/webhooks/{webhookId} | Remover um webhook |
| [**resend_delivery**](WebhooksApi.md#resend_delivery) | **POST** /v1/webhooks/deliveries/{deliveryId}/attempts | Reenviar uma entrega |
| [**update_webhook**](WebhooksApi.md#update_webhook) | **PATCH** /v1/webhooks/{webhookId} | Alterar um webhook |


## create_webhook

> <Webhook> create_webhook(create_webhook_request)

Criar um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
create_webhook_request = PayzuCell::CreateWebhookRequest.new({url: 'url_example'}) # CreateWebhookRequest | 

begin
  # Criar um webhook
  result = api_instance.create_webhook(create_webhook_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->create_webhook: #{e}"
end
```

#### Using the create_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Webhook>, Integer, Hash)> create_webhook_with_http_info(create_webhook_request)

```ruby
begin
  # Criar um webhook
  data, status_code, headers = api_instance.create_webhook_with_http_info(create_webhook_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Webhook>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->create_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_webhook_request** | [**CreateWebhookRequest**](CreateWebhookRequest.md) |  |  |

### Return type

[**Webhook**](Webhook.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_attempt

> <WebhookDeliveryAttempt> get_attempt(attempt_id)

Consultar uma tentativa

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
attempt_id = 'attempt_id_example' # String | ID da tentativa.

begin
  # Consultar uma tentativa
  result = api_instance.get_attempt(attempt_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_attempt: #{e}"
end
```

#### Using the get_attempt_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryAttempt>, Integer, Hash)> get_attempt_with_http_info(attempt_id)

```ruby
begin
  # Consultar uma tentativa
  data, status_code, headers = api_instance.get_attempt_with_http_info(attempt_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryAttempt>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_attempt_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **attempt_id** | **String** | ID da tentativa. |  |

### Return type

[**WebhookDeliveryAttempt**](WebhookDeliveryAttempt.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_delivery

> <WebhookDelivery> get_delivery(delivery_id)

Consultar uma entrega

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
delivery_id = 'delivery_id_example' # String | ID da entrega.

begin
  # Consultar uma entrega
  result = api_instance.get_delivery(delivery_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_delivery: #{e}"
end
```

#### Using the get_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDelivery>, Integer, Hash)> get_delivery_with_http_info(delivery_id)

```ruby
begin
  # Consultar uma entrega
  data, status_code, headers = api_instance.get_delivery_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDelivery>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | ID da entrega. |  |

### Return type

[**WebhookDelivery**](WebhookDelivery.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhook

> <Webhook> get_webhook(webhook_id)

Consultar um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
webhook_id = 'webhook_id_example' # String | ID do webhook.

begin
  # Consultar um webhook
  result = api_instance.get_webhook(webhook_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook: #{e}"
end
```

#### Using the get_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Webhook>, Integer, Hash)> get_webhook_with_http_info(webhook_id)

```ruby
begin
  # Consultar um webhook
  data, status_code, headers = api_instance.get_webhook_with_http_info(webhook_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Webhook>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | ID do webhook. |  |

### Return type

[**Webhook**](Webhook.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_attempts

> <WebhookDeliveryAttemptPage> list_attempts(opts)

Listar as tentativas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'pending', # String | Filtra pela situação.
  trigger: 'automatic', # String | Filtra pela origem.
  response_status: 789, # Integer | Filtra pelo código HTTP da resposta.
  created_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas a partir deste instante, inclusive.
  created_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas até este instante, inclusive.
  sort_direction: 'desc', # String | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
  webhook_id: 'webhook_id_example', # String | Filtra pelo webhook.
  delivery_id: 'delivery_id_example' # String | Filtra pela entrega.
}

begin
  # Listar as tentativas
  result = api_instance.list_attempts(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_attempts: #{e}"
end
```

#### Using the list_attempts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryAttemptPage>, Integer, Hash)> list_attempts_with_http_info(opts)

```ruby
begin
  # Listar as tentativas
  data, status_code, headers = api_instance.list_attempts_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryAttemptPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_attempts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação. | [optional] |
| **trigger** | **String** | Filtra pela origem. | [optional] |
| **response_status** | **Integer** | Filtra pelo código HTTP da resposta. | [optional] |
| **created_at_from** | **Time** | Criadas a partir deste instante, inclusive. | [optional] |
| **created_at_to** | **Time** | Criadas até este instante, inclusive. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |
| **webhook_id** | **String** | Filtra pelo webhook. | [optional] |
| **delivery_id** | **String** | Filtra pela entrega. | [optional] |

### Return type

[**WebhookDeliveryAttemptPage**](WebhookDeliveryAttemptPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_deliveries

> <WebhookDeliveryPage> list_deliveries(opts)

Listar as entregas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'pending', # String | Filtra pela situação.
  event_type: 'line.activated', # String | Filtra pelo tipo do evento.
  created_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas a partir deste instante, inclusive.
  created_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas até este instante, inclusive.
  sort_direction: 'desc', # String | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
  webhook_id: 'webhook_id_example' # String | Filtra pelo webhook.
}

begin
  # Listar as entregas
  result = api_instance.list_deliveries(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_deliveries: #{e}"
end
```

#### Using the list_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryPage>, Integer, Hash)> list_deliveries_with_http_info(opts)

```ruby
begin
  # Listar as entregas
  data, status_code, headers = api_instance.list_deliveries_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação. | [optional] |
| **event_type** | **String** | Filtra pelo tipo do evento. | [optional] |
| **created_at_from** | **Time** | Criadas a partir deste instante, inclusive. | [optional] |
| **created_at_to** | **Time** | Criadas até este instante, inclusive. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |
| **webhook_id** | **String** | Filtra pelo webhook. | [optional] |

### Return type

[**WebhookDeliveryPage**](WebhookDeliveryPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_delivery_attempts

> <WebhookDeliveryAttemptPage> list_delivery_attempts(delivery_id, opts)

Listar as tentativas de uma entrega

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
delivery_id = 'delivery_id_example' # String | ID da entrega.
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'desc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as tentativas de uma entrega
  result = api_instance.list_delivery_attempts(delivery_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_delivery_attempts: #{e}"
end
```

#### Using the list_delivery_attempts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryAttemptPage>, Integer, Hash)> list_delivery_attempts_with_http_info(delivery_id, opts)

```ruby
begin
  # Listar as tentativas de uma entrega
  data, status_code, headers = api_instance.list_delivery_attempts_with_http_info(delivery_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryAttemptPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_delivery_attempts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | ID da entrega. |  |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**WebhookDeliveryAttemptPage**](WebhookDeliveryAttemptPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_webhook_attempts

> <WebhookDeliveryAttemptPage> list_webhook_attempts(webhook_id, opts)

Listar as tentativas de um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
webhook_id = 'webhook_id_example' # String | ID do webhook.
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'pending', # String | Filtra pela situação.
  trigger: 'automatic', # String | Filtra pela origem.
  response_status: 789, # Integer | Filtra pelo código HTTP da resposta.
  created_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas a partir deste instante, inclusive.
  created_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas até este instante, inclusive.
  sort_direction: 'desc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as tentativas de um webhook
  result = api_instance.list_webhook_attempts(webhook_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_attempts: #{e}"
end
```

#### Using the list_webhook_attempts_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryAttemptPage>, Integer, Hash)> list_webhook_attempts_with_http_info(webhook_id, opts)

```ruby
begin
  # Listar as tentativas de um webhook
  data, status_code, headers = api_instance.list_webhook_attempts_with_http_info(webhook_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryAttemptPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_attempts_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | ID do webhook. |  |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação. | [optional] |
| **trigger** | **String** | Filtra pela origem. | [optional] |
| **response_status** | **Integer** | Filtra pelo código HTTP da resposta. | [optional] |
| **created_at_from** | **Time** | Criadas a partir deste instante, inclusive. | [optional] |
| **created_at_to** | **Time** | Criadas até este instante, inclusive. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**WebhookDeliveryAttemptPage**](WebhookDeliveryAttemptPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_webhook_deliveries

> <WebhookDeliveryPage> list_webhook_deliveries(webhook_id, opts)

Listar as entregas de um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
webhook_id = 'webhook_id_example' # String | ID do webhook.
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  status: 'pending', # String | Filtra pela situação.
  event_type: 'line.activated', # String | Filtra pelo tipo do evento.
  created_at_from: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas a partir deste instante, inclusive.
  created_at_to: Time.parse('2026-11-20T14:32:10.000Z'), # Time | Criadas até este instante, inclusive.
  sort_direction: 'desc' # String | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as entregas de um webhook
  result = api_instance.list_webhook_deliveries(webhook_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_deliveries: #{e}"
end
```

#### Using the list_webhook_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryPage>, Integer, Hash)> list_webhook_deliveries_with_http_info(webhook_id, opts)

```ruby
begin
  # Listar as entregas de um webhook
  data, status_code, headers = api_instance.list_webhook_deliveries_with_http_info(webhook_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | ID do webhook. |  |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **status** | **String** | Filtra pela situação. | [optional] |
| **event_type** | **String** | Filtra pelo tipo do evento. | [optional] |
| **created_at_from** | **Time** | Criadas a partir deste instante, inclusive. | [optional] |
| **created_at_to** | **Time** | Criadas até este instante, inclusive. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**WebhookDeliveryPage**](WebhookDeliveryPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_webhooks

> <WebhookPage> list_webhooks(opts)

Listar os webhooks

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
opts = {
  active: 'true' # String | Filtra pelos ativos (true) ou pausados (false).
}

begin
  # Listar os webhooks
  result = api_instance.list_webhooks(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhooks: #{e}"
end
```

#### Using the list_webhooks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookPage>, Integer, Hash)> list_webhooks_with_http_info(opts)

```ruby
begin
  # Listar os webhooks
  data, status_code, headers = api_instance.list_webhooks_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->list_webhooks_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **active** | **String** | Filtra pelos ativos (true) ou pausados (false). | [optional] |

### Return type

[**WebhookPage**](WebhookPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## remove_webhook

> remove_webhook(webhook_id)

Remover um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
webhook_id = 'webhook_id_example' # String | ID do webhook.

begin
  # Remover um webhook
  api_instance.remove_webhook(webhook_id)
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->remove_webhook: #{e}"
end
```

#### Using the remove_webhook_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> remove_webhook_with_http_info(webhook_id)

```ruby
begin
  # Remover um webhook
  data, status_code, headers = api_instance.remove_webhook_with_http_info(webhook_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->remove_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | ID do webhook. |  |

### Return type

nil (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## resend_delivery

> <WebhookDeliveryAttempt> resend_delivery(delivery_id)

Reenviar uma entrega

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
delivery_id = 'delivery_id_example' # String | ID da entrega.

begin
  # Reenviar uma entrega
  result = api_instance.resend_delivery(delivery_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->resend_delivery: #{e}"
end
```

#### Using the resend_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryAttempt>, Integer, Hash)> resend_delivery_with_http_info(delivery_id)

```ruby
begin
  # Reenviar uma entrega
  data, status_code, headers = api_instance.resend_delivery_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryAttempt>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->resend_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | ID da entrega. |  |

### Return type

[**WebhookDeliveryAttempt**](WebhookDeliveryAttempt.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_webhook

> <Webhook> update_webhook(webhook_id, update_webhook_request)

Alterar um webhook

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::WebhooksApi.new
webhook_id = 'webhook_id_example' # String | ID do webhook.
update_webhook_request = PayzuCell::UpdateWebhookRequest.new # UpdateWebhookRequest | 

begin
  # Alterar um webhook
  result = api_instance.update_webhook(webhook_id, update_webhook_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->update_webhook: #{e}"
end
```

#### Using the update_webhook_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Webhook>, Integer, Hash)> update_webhook_with_http_info(webhook_id, update_webhook_request)

```ruby
begin
  # Alterar um webhook
  data, status_code, headers = api_instance.update_webhook_with_http_info(webhook_id, update_webhook_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Webhook>
rescue PayzuCell::ApiError => e
  puts "Error when calling WebhooksApi->update_webhook_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_id** | **String** | ID do webhook. |  |
| **update_webhook_request** | [**UpdateWebhookRequest**](UpdateWebhookRequest.md) |  |  |

### Return type

[**Webhook**](Webhook.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

