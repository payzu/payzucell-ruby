# PayzuCell::Line

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Identificador da linha. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **status** | **String** | Situação da linha. A compra que espera o pagamento ainda não é linha. | [optional] |
| **nickname** | **String** | Apelido da linha; nulo sem apelido. | [optional] |
| **msisdn** | **String** | Número com DDI e DDD; nulo antes da ativação. | [optional] |
| **iccid** | **String** | ICCID do chip. | [optional] |
| **sim_type** | **String** | Tipo do chip. | [optional] |
| **biometry_status** | **String** | Situação da biometria. | [optional] |
| **due_day** | **Integer** | Dia de vencimento fixado pelo atendimento; nulo sem dia fixo. | [optional] |
| **billing_exempt** | **Boolean** | Linha isenta de cobrança. | [optional] |
| **customer** | [**AccountCompany**](AccountCompany.md) | Titular da linha. | [optional] |
| **plan** | [**LinePlan**](LinePlan.md) | Plano atual da linha. | [optional] |
| **next_plan** | [**LinePlan**](LinePlan.md) | Plano que entra na próxima renovação; nulo sem troca agendada. | [optional] |
| **cost_center** | [**LineCostCenter**](LineCostCenter.md) | Centro de custo em que a linha está; nulo sem centro de custo. | [optional] |
| **group** | [**LineGroupReference**](LineGroupReference.md) | Grupo de linhas em que a linha está; nulo sem grupo. | [optional] |
| **recurring_card** | [**LineRecurringCard**](LineRecurringCard.md) | Cartão recorrente ativo ou agendado; nulo quando a linha paga cada fatura por Pix ou cartão avulso. | [optional] |
| **cycle_ends_date** | **String** | Último dia do ciclo pago. | [optional] |
| **renewed_until_date** | **String** | Fim do ciclo seguinte, quando a renovação dele já está paga e a recarga está agendada para cycle_ends_date. Nulo sem renovação paga do próximo ciclo. | [optional] |
| **activated_at** | **String** | Data e hora da ativação em UTC; nula antes da ativação. | [optional] |
| **cancellation_scheduled_at** | **String** | Data e hora em UTC em que o cancelamento pedido entra em vigor. No agendado, é o fim do ciclo atual. No imediato, é o momento do pedido, até a operadora confirmar. Nula sem cancelamento pendente. | [optional] |
| **canceled_at** | **String** | Data e hora do cancelamento em UTC; nula se a linha não está cancelada. | [optional] |
| **created_at** | **String** | Data e hora do registro em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Line.new(
  id: null,
  environment: null,
  status: null,
  nickname: null,
  msisdn: null,
  iccid: null,
  sim_type: null,
  biometry_status: null,
  due_day: null,
  billing_exempt: null,
  customer: null,
  plan: null,
  next_plan: null,
  cost_center: null,
  group: null,
  recurring_card: null,
  cycle_ends_date: null,
  renewed_until_date: null,
  activated_at: null,
  cancellation_scheduled_at: null,
  canceled_at: null,
  created_at: null
)
```

