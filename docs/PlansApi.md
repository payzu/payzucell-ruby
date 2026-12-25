# PayzuCell::PlansApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_plan**](PlansApi.md#get_plan) | **GET** /v1/plans/{planId} | Consultar um plano à venda |
| [**list_area_codes**](PlansApi.md#list_area_codes) | **GET** /v1/areacodes | Listar os DDDs |
| [**list_plans**](PlansApi.md#list_plans) | **GET** /v1/plans | Listar os planos à venda |


## get_plan

> <Plan> get_plan(plan_id)

Consultar um plano à venda

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::PlansApi.new
plan_id = 'plan_id_example' # String | ID do plano.

begin
  # Consultar um plano à venda
  result = api_instance.get_plan(plan_id)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->get_plan: #{e}"
end
```

#### Using the get_plan_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Plan>, Integer, Hash)> get_plan_with_http_info(plan_id)

```ruby
begin
  # Consultar um plano à venda
  data, status_code, headers = api_instance.get_plan_with_http_info(plan_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Plan>
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->get_plan_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **plan_id** | **String** | ID do plano. |  |

### Return type

[**Plan**](Plan.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_area_codes

> <AreaCodePage> list_area_codes

Listar os DDDs

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::PlansApi.new

begin
  # Listar os DDDs
  result = api_instance.list_area_codes
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->list_area_codes: #{e}"
end
```

#### Using the list_area_codes_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AreaCodePage>, Integer, Hash)> list_area_codes_with_http_info

```ruby
begin
  # Listar os DDDs
  data, status_code, headers = api_instance.list_area_codes_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AreaCodePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->list_area_codes_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**AreaCodePage**](AreaCodePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_plans

> <PlanPage> list_plans

Listar os planos à venda

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::PlansApi.new

begin
  # Listar os planos à venda
  result = api_instance.list_plans
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->list_plans: #{e}"
end
```

#### Using the list_plans_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PlanPage>, Integer, Hash)> list_plans_with_http_info

```ruby
begin
  # Listar os planos à venda
  data, status_code, headers = api_instance.list_plans_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PlanPage>
rescue PayzuCell::ApiError => e
  puts "Error when calling PlansApi->list_plans_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**PlanPage**](PlanPage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

