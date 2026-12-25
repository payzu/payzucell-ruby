# PayzuCell::ActivationsApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_activation**](ActivationsApi.md#create_activation) | **POST** /v1/activations | Pedir uma linha nova |
| [**get_activation**](ActivationsApi.md#get_activation) | **GET** /v1/activations/{activationId} | Acompanhar a compra de uma linha |
| [**replace_line_sim**](ActivationsApi.md#replace_line_sim) | **POST** /v1/lines/{lineId}/sims/replacements | Trocar o chip de uma ativação recusada |


## create_activation

> <Activation> create_activation(create_activation_request)

Pedir uma linha nova

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ActivationsApi.new
create_activation_request = PayzuCell::CreateActivationRequest.new({plan_id: 'plan_id_example', area_code: 'area_code_example', sim: 3.56}) # CreateActivationRequest | 

begin
  # Pedir uma linha nova
  result = api_instance.create_activation(create_activation_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->create_activation: #{e}"
end
```

#### Using the create_activation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Activation>, Integer, Hash)> create_activation_with_http_info(create_activation_request)

```ruby
begin
  # Pedir uma linha nova
  data, status_code, headers = api_instance.create_activation_with_http_info(create_activation_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Activation>
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->create_activation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **create_activation_request** | [**CreateActivationRequest**](CreateActivationRequest.md) |  |  |

### Return type

[**Activation**](Activation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_activation

> <Activation> get_activation(activation_id)

Acompanhar a compra de uma linha

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ActivationsApi.new
activation_id = 'activation_id_example' # String | ID da ativação, de POST /v1/activations.

begin
  # Acompanhar a compra de uma linha
  result = api_instance.get_activation(activation_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->get_activation: #{e}"
end
```

#### Using the get_activation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Activation>, Integer, Hash)> get_activation_with_http_info(activation_id)

```ruby
begin
  # Acompanhar a compra de uma linha
  data, status_code, headers = api_instance.get_activation_with_http_info(activation_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Activation>
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->get_activation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **activation_id** | **String** | ID da ativação, de POST /v1/activations. |  |

### Return type

[**Activation**](Activation.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## replace_line_sim

> <Line> replace_line_sim(line_id, replace_line_sim_request)

Trocar o chip de uma ativação recusada

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::ActivationsApi.new
line_id = 'line_id_example' # String | ID da linha.
replace_line_sim_request = PayzuCell::ReplaceLineSimRequest.new({iccid: 'iccid_example'}) # ReplaceLineSimRequest | 

begin
  # Trocar o chip de uma ativação recusada
  result = api_instance.replace_line_sim(line_id, replace_line_sim_request)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->replace_line_sim: #{e}"
end
```

#### Using the replace_line_sim_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Line>, Integer, Hash)> replace_line_sim_with_http_info(line_id, replace_line_sim_request)

```ruby
begin
  # Trocar o chip de uma ativação recusada
  data, status_code, headers = api_instance.replace_line_sim_with_http_info(line_id, replace_line_sim_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Line>
rescue PayzuCell::ApiError => e
  puts "Error when calling ActivationsApi->replace_line_sim_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **line_id** | **String** | ID da linha. |  |
| **replace_line_sim_request** | [**ReplaceLineSimRequest**](ReplaceLineSimRequest.md) |  |  |

### Return type

[**Line**](Line.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

