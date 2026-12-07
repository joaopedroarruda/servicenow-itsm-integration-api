# ServiceNow — IT Service Management & Integration (`ITSM_Integration_v1`)

Projeto prático desenvolvido na plataforma **ServiceNow** focado na automatização de processos de ITSM, gestão de níveis de serviço (SLAs) e integrações REST (Inbound e Outbound).

---

## 🚀 Funcionalidades Implementadas

* **Catálogo de Serviços e Gestão de Incidentes:** Criação de item de catálogo (*Solicitar Notebook*), Record Producer (*Reportar problema técnico*), *Catalog Client Scripts* dinâmicos e *UI Policies*.
* **Automação no Workflow Studio (Flow Designer):** Fluxo de aprovação de gestor, geração automática de *Catalog Tasks*, atualização de registos e tratamento de exceções.
* **Integração Outbound REST (ViaCEP):** Consulta automática de endereço a partir do CEP informado na solicitação, preenchendo os dados no registo.
* **Scripted REST API (`ITSM_Portfolio_API`):** Endpoint personalizado (`POST /api/x_2073319_it_ser_0/itsm_portfolio_api/incident`) para abertura externa de incidentes com retorno HTTP `201 Created` e JSON estruturado.
* **Gestão de SLAs e Analytics:** Configuração de *SLA Definitions* (Resposta e Resolução) e relatórios visuais no *Platform Analytics* para acompanhamento de incidentes por prioridade.

---

## 📸 Evidências do Projeto

### 1. Automação no Workflow Studio (Flow Designer)
![Fluxo de Solicitação de Notebook — Parte 1](prints/flow-1.png)
![Fluxo de Solicitação de Notebook — Parte 2](prints/flow-2.png)

### 2. Integração Outbound REST (ViaCEP)
![Configuração Outbound REST ViaCEP](prints/via-cep.png)

### 3. Scripted REST API (`POST /incident`)
![Rota Scripted REST API](prints/rest-api-1.png)
![Código Scripted REST API](prints/rest-api-2.png)

### 4. Relatório de Incidentes por Prioridade
![Gráfico de Incidentes por Prioridade](prints/dashboard.png)

---

## 📦 Como Instalar (Update Set)

1. Transfira o ficheiro `.xml` do Update Set disponível na raiz deste repositório.
2. Na sua instância ServiceNow (PDI), aceda a **System Update Sets > Retrieved Update Sets**.
3. Clique em **Import Update Set from XML**, selecione o ficheiro transferido e clique em **Upload**.
4. Abra o Update Set importado, clique em **Preview Update Set** e, após a validação, clique em **Commit Update Set**.
