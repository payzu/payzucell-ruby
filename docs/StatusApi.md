# PayzuCell::StatusApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_healthz**](StatusApi.md#get_healthz) | **GET** /healthz | Verificar se o serviço está no ar |
| [**get_readyz**](StatusApi.md#get_readyz) | **GET** /readyz | Verificar se o serviço está pronto |


## get_healthz

> <ServiceStatus> get_healthz

Verificar se o serviço está no ar

### Examples

```ruby
require 'time'
require 'payzucell'

api_instance = PayzuCell::StatusApi.new

begin
  # Verificar se o serviço está no ar
  result = api_instance.get_healthz
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling StatusApi->get_healthz: #{e}"
end
```

#### Using the get_healthz_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ServiceStatus>, Integer, Hash)> get_healthz_with_http_info

```ruby
begin
  # Verificar se o serviço está no ar
  data, status_code, headers = api_instance.get_healthz_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ServiceStatus>
rescue PayzuCell::ApiError => e
  puts "Error when calling StatusApi->get_healthz_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ServiceStatus**](ServiceStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_readyz

> <ServiceStatus> get_readyz

Verificar se o serviço está pronto

### Examples

```ruby
require 'time'
require 'payzucell'

api_instance = PayzuCell::StatusApi.new

begin
  # Verificar se o serviço está pronto
  result = api_instance.get_readyz
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling StatusApi->get_readyz: #{e}"
end
```

#### Using the get_readyz_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ServiceStatus>, Integer, Hash)> get_readyz_with_http_info

```ruby
begin
  # Verificar se o serviço está pronto
  data, status_code, headers = api_instance.get_readyz_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ServiceStatus>
rescue PayzuCell::ApiError => e
  puts "Error when calling StatusApi->get_readyz_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ServiceStatus**](ServiceStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

