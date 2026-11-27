# Arquitetura de Sistema — Venda de Ingressos de Alta Concorrência

Proposta de arquitetura que sustente picos simultâneos de acesso na venda de ingressos limitados, garantindo ordenação por chegada e integridade do estoque.

![Diagrama de Arquitetura](./diagrama.BigDataCorp.png)

## Decisões Arquiteturais

### 1. Controle de Entrada 
* **Balanceador de Carga + API Stateless:** Distribui as requisições entre múltiplas instâncias da aplicação sem depender de estado local.
* **Fila de Espera FIFO:** Ao acessar o sistema, o usuário recebe um registro de entrada ordenado por timestamp. A posição na fila depende exclusivamente do momento de chegada, evitando que clientes com conexões mais rápidas ultrapassem usuários com internet lenta durante o carregamento da página.
* **Processador de Fila:** Libera os usuários em lotes controlados conforme a capacidade de processamento da etapa de compra, emitindo um token temporário de acesso.

### 2. Reserva e Pagamento 
* **Bloqueio Temporário de Estoque:** Ao selecionar o ingresso, o registro no banco de dados relacional passa para o estado `RESERVADO` com prazo de expiração (ex.: 10 minutos), para impedir venda duplicada.
* **Processamento Assíncrono de Pagamento:** A cobrança via gateway externo ocorre de forma separada por meio de fila e processador dedicado.
* **Confirmação ou Estorno:** A confirmação do pagamento via webhook altera o status do ingresso para `VENDIDO`. Em caso de recusa ou expiração do tempo limite da reserva, o ingresso retorna automaticamente para `DISPONIVEL`.
