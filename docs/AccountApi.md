# PayzuCell::AccountApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_me**](AccountApi.md#get_me) | **GET** /v1/account | Consultar a identidade da chave |


## get_me

> <Account> get_me

Consultar a identidade da chave

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::AccountApi.new

begin
  # Consultar a identidade da chave
  result = api_instance.get_me
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling AccountApi->get_me: #{e}"
end
```

#### Using the get_me_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Account>, Integer, Hash)> get_me_with_http_info

```ruby
begin
  # Consultar a identidade da chave
  data, status_code, headers = api_instance.get_me_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Account>
rescue PayzuCell::ApiError => e
  puts "Error when calling AccountApi->get_me_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**Account**](Account.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

