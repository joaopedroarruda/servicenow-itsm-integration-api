# ServiceNow ITSM & REST API Integration (`ITSM_Integration_v1`)

Projeto de portfólio desenvolvido em ServiceNow para automação de processos ITSM, gerenciamento de SLAs, integração REST externa e visualização de indicadores.

## O que foi desenvolvido
- **Service Catalog & Flow Designer:** Item de catálogo para solicitação de equipamentos com fluxo automatizado de aprovação e tarefas.
- **Record Producer & Scripts:** Formulário para abertura de incidentes técnicos com regras dinâmicas no cliente (*Client Scripts* / *UI Policies*) e validações no servidor (*Business Rules*).
- **SLA Management:** Definições de SLA de Resposta e Resolução para controle de prazos de atendimento.
- **Scripted REST API (`ITSM_Portfolio_API`):** Endpoint `POST /incident` com autenticação *Basic Auth*, tratamento de campos obrigatórios e validação externa via Postman (`201 Created`).
- **Platform Analytics:** Dashboard (`ITSM Integration Dashboard`) com gráfico de barras agrupando incidentes por prioridade (`Incidents by Priority`).

## Como importar na sua instância ServiceNow
1. Baixe o arquivo `.xml` disponível neste repositório.
2. Na sua instância ServiceNow, acesse **System Update Sets > Retrieved Update Sets**.
3. Clique em **Import Update Set from XML**, selecione o arquivo e faça o **Preview** e **Commit**.
