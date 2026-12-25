# PayzuCell::Task

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da tarefa. | [optional] |
| **type** | **String** | Operação da tarefa. Hoje só existe a troca do centro de custo das linhas. | [optional] |
| **status** | **String** | pending antes da primeira execução, running enquanto há item pendente, succeeded com todos os itens aplicados, failed com algum item com falha ou interrompido. | [optional] |
| **external_id** | **String** | external_id enviado na criação do lote, como veio; nulo quando o lote não teve. | [optional] |
| **total_count** | **Integer** | Itens enviados na tarefa. | [optional] |
| **applied_count** | **Integer** | Itens aplicados. | [optional] |
| **failed_count** | **Integer** | Itens que não foram aplicados. | [optional] |
| **pending_count** | **Integer** | Itens ainda não processados. | [optional] |
| **interrupted_count** | **Integer** | Itens não processados porque a tarefa passou do limite de execuções. | [optional] |
| **created_at** | **String** | Criação da tarefa em UTC. | [optional] |
| **updated_at** | **String** | Última alteração da tarefa em UTC. | [optional] |
| **started_at** | **String** | Primeira execução em UTC; nula antes dela. | [optional] |
| **finished_at** | **String** | Fim da tarefa em UTC; nulo enquanto há item pendente. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Task.new(
  id: null,
  type: null,
  status: null,
  external_id: null,
  total_count: null,
  applied_count: null,
  failed_count: null,
  pending_count: null,
  interrupted_count: null,
  created_at: null,
  updated_at: null,
  started_at: null,
  finished_at: null
)
```

