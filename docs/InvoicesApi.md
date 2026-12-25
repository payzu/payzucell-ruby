# PayzuCell::InvoicesApi

All URIs are relative to *https://api.payzucell.com.br*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_invoice**](InvoicesApi.md#get_invoice) | **GET** /v1/invoices/{invoiceId} | Consultar uma fatura |
| [**list_invoice_lines**](InvoicesApi.md#list_invoice_lines) | **GET** /v1/invoices/{invoiceId}/lines | Listar as linhas de uma fatura |
| [**list_invoices**](InvoicesApi.md#list_invoices) | **GET** /v1/invoices | Listar as faturas |


## get_invoice

> <Invoice> get_invoice(invoice_id, opts)

Consultar uma fatura

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::InvoicesApi.new
invoice_id = 'invoice_id_example' # String | ID da fatura.
opts = {
  format: 'json' # String | Formato da resposta. json devolve a fatura, e pdf, o arquivo dela.
}

begin
  # Consultar uma fatura
  result = api_instance.get_invoice(invoice_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->get_invoice: #{e}"
end
```

#### Using the get_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Invoice>, Integer, Hash)> get_invoice_with_http_info(invoice_id, opts)

```ruby
begin
  # Consultar uma fatura
  data, status_code, headers = api_instance.get_invoice_with_http_info(invoice_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Invoice>
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->get_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **invoice_id** | **String** | ID da fatura. |  |
| **format** | **String** | Formato da resposta. json devolve a fatura, e pdf, o arquivo dela. | [optional] |

### Return type

[**Invoice**](Invoice.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, application/pdf


## list_invoice_lines

> <InvoiceLinePage> list_invoice_lines(invoice_id, opts)

Listar as linhas de uma fatura

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::InvoicesApi.new
invoice_id = 'invoice_id_example' # String | ID da fatura.
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'asc' # String | Ordem por amount e line_id. Sem o parâmetro, vale desc, do maior valor para o menor. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
}

begin
  # Listar as linhas de uma fatura
  result = api_instance.list_invoice_lines(invoice_id, opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->list_invoice_lines: #{e}"
end
```

#### Using the list_invoice_lines_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoiceLinePage>, Integer, Hash)> list_invoice_lines_with_http_info(invoice_id, opts)

```ruby
begin
  # Listar as linhas de uma fatura
  data, status_code, headers = api_instance.list_invoice_lines_with_http_info(invoice_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoiceLinePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->list_invoice_lines_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **invoice_id** | **String** | ID da fatura. |  |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem por amount e line_id. Sem o parâmetro, vale desc, do maior valor para o menor. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |

### Return type

[**InvoiceLinePage**](InvoiceLinePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_invoices

> <InvoicePage> list_invoices(opts)

Listar as faturas

### Examples

```ruby
require 'time'
require 'payzucell'
# setup authorization
PayzuCell.configure do |config|
  # Configure Bearer authorization: bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = PayzuCell::InvoicesApi.new
opts = {
  cursor: 'cursor_example', # String | Cursor devolvido em next_cursor da página anterior; omitido na primeira página.
  limit: 789, # Integer | Quantidade máxima de itens por página.
  sort_direction: 'asc', # String | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001.
  reference_month: '2026-11', # String | Só a fatura deste mês, YYYY-MM.
  reference_month_from: '2026-11', # String | Faturas deste mês em diante, YYYY-MM.
  reference_month_to: '2026-11', # String | Faturas até este mês, YYYY-MM.
  status: 'open' # String | Situação da fatura pelas cobranças dela agora. Em open, alguma cobrança do total segue pendente. Em paid, todas estão pagas. Em unpaid, nenhuma segue pendente, e alguma expirou ou foi cancelada sem pagamento.
}

begin
  # Listar as faturas
  result = api_instance.list_invoices(opts)
  p result
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->list_invoices: #{e}"
end
```

#### Using the list_invoices_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<InvoicePage>, Integer, Hash)> list_invoices_with_http_info(opts)

```ruby
begin
  # Listar as faturas
  data, status_code, headers = api_instance.list_invoices_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <InvoicePage>
rescue PayzuCell::ApiError => e
  puts "Error when calling InvoicesApi->list_invoices_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cursor** | **String** | Cursor devolvido em next_cursor da página anterior; omitido na primeira página. | [optional] |
| **limit** | **Integer** | Quantidade máxima de itens por página. | [optional] |
| **sort_direction** | **String** | Ordem por created_at e id. Sem o parâmetro, vale desc, da mais nova para a mais antiga. Com cursor, vale a ordem dele. Outra ordem responde 400 com PZC001. | [optional] |
| **reference_month** | **String** | Só a fatura deste mês, YYYY-MM. | [optional] |
| **reference_month_from** | **String** | Faturas deste mês em diante, YYYY-MM. | [optional] |
| **reference_month_to** | **String** | Faturas até este mês, YYYY-MM. | [optional] |
| **status** | **String** | Situação da fatura pelas cobranças dela agora. Em open, alguma cobrança do total segue pendente. Em paid, todas estão pagas. Em unpaid, nenhuma segue pendente, e alguma expirou ou foi cancelada sem pagamento. | [optional] |

### Return type

[**InvoicePage**](InvoicePage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

