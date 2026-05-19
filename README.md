# 🏥 Plataforma de Saúde em Nuvem (Cloud Health Platform)

> **"É uma plataforma de saúde em nuvem onde cada funcionalidade roda de forma independente, se comunica por eventos em tempo real, armazena dados com segurança e é monitorada continuamente."**

---

## 📌 Índice
1. [Visão Geral](#-visão-geral)
2. [Arquitetura do Sistema](#-arquitetura-do-sistema)
3. [Detalhamento dos Componentes](#-detalhamento-dos-componentes)
   - [1. Entrada & Clientes](#1-entrada--clientes)
   - [2. API Gateway](#2-api-gateway)
   - [3. Microsserviços (O Coração do Sistema)](#3-microsserviços-o-coração-do-sistema)
   - [4. Event Stream (O Sistema Nervoso)](#4-event-stream-o-sistema-nervoso)
   - [5. Data Stores (Persistência & Backup)](#5-data-stores-persistência--backup)
   - [6. Observabilidade, Segurança & Governança](#6-observabilidade-segurança--governança)
4. [Fluxo de Dados de Ponta a Ponta](#-fluxo-de-dados-de-ponta-a-ponta)
5. [Benefícios e Boas Práticas AWS Adotadas](#-benefícios-e-boas-práticas-aws-adotadas)
6. [Como Executar e Contribuir](#-como-executar-e-contribuir)

---

## 🔍 Visão Geral

Esta plataforma representa uma arquitetura de referência moderna para a área da saúde (**Healthcare SaaS**), focada em alta disponibilidade, escalabilidade horizontal, resiliência a falhas, conformidade com regulamentos de segurança de dados biológicos/médicos (como a **LGPD** no Brasil e **HIPAA** nos EUA) e processamento orientado a eventos em tempo real.

O ecossistema é baseado em microsserviços desacoplados que utilizam mensageria gerenciada de alta performance, armazenamento híbrido (relacional e de objetos) e monitoramento robusto de ponta a ponta na nuvem **AWS**.

---

## 🏗️ Arquitetura do Sistema

Abaixo, apresenta-se a representação visual da arquitetura desenhada para este fluxo de saúde:

### 📈 Diagrama de Fluxo e Componentes (Visão de Infraestrutura)

![Arquitetura do Sistema](images/desafio.png)


---

## 🛠️ Detalhamento dos Componentes

### 1. Entrada & Clientes
Os usuários interagem com a plataforma de forma multiplataforma (Web e Mobile) de maneira segura e eficiente.
*   **Protocolo de Comunicação**: Toda comunicação externa utiliza estritamente **HTTPS (TLS 1.3)** para garantir a criptografia em trânsito dos dados sensíveis dos pacientes.
*   **Perfis de Acesso**:
    *   **Médicos e Enfermeiros**: Acessam painéis clínicos detalhados, prescrevem receitas e solicitam exames (via aplicação Web corporativa).
    *   **Pacientes**: Consultam seus laudos, histórico clínico, agendamentos e status dos seus exames (via aplicação Mobile ou Portal do Paciente).
    *   **Administradores**: Monitoram o uso da plataforma, gerenciam permissões de acessos e analisam relatórios de performance (via Painel Admin Web).

### 2. API Gateway
O **Amazon API Gateway** atua como a única e robusta porta de entrada para todas as APIs da plataforma. Ele isola a arquitetura de microsserviços da internet pública, fornecendo:
*   **Autenticação e Autorização**: Integração nativa com o **AWS Cognito** (gerenciando fluxos de login, recuperação de senha e MFA) ou provedores de identidade federados (OAuth2 / OIDC) para garantir que toda requisição HTTPS seja autenticada antes de atingir a lógica interna.
*   **Rate Limiting & Throttling**: Proteção automática contra ataques de negação de serviço (DoS/DDoS) e abusos de uso, controlando a cota máxima de requisições por segundo por cliente.
*   **Roteamento Inteligente**: Direciona as requisições baseadas nas rotas e caminhos de URL (ex: requisições para `/api/v1/patients/*` são direcionadas ao `Patient Service`).
*   **CORS e Cabeçalhos de Segurança**: Tratamento centralizado de CORS, inserção de cabeçalhos de segurança (HSTS, CSP) e mascaramento de erros internos para evitar vazamento de dados de infraestrutura.

### 3. Microsserviços (O Coração do Sistema)
Implementados de forma 100% independente, os microsserviços utilizam containers (empacotados via Docker e gerenciados de forma serverless por **AWS ECS Fargate** ou **Amazon EKS**), garantindo escalabilidade ágil e deploy sem downtime (Blue/Green Deployments).

| Microsserviço | Responsabilidade Principal | Integrações de Dados |
| :--- | :--- | :--- |
| **Patient Service** | Cadastro completo de pacientes, prontuários eletrônicos (EHR), histórico de consultas e dados demográficos e clínicos essenciais. | PostgreSQL (RDS) e S3 (Laudos estruturados/documentos) |
| **Order Service** | Emissão, validação e controle de pedidos médicos (exames laboratoriais, receitas de medicamentos controlados e procedimentos cirúrgicos). | PostgreSQL (RDS) para persistência de transações de pedidos |
| **Traceability Service** | Rastreamento preciso do ciclo de vida de cada pedido ou insumo hospitalar. Garante auditoria completa ("Chain of Custody") desde a coleta até o laudo final. | PostgreSQL (RDS) e consumo em tempo real do fluxo de eventos Kafka |
| **AI & Analytics** | Processamento analítico em tempo real, geração de alertas clínicos (ex: detecção de riscos críticos de saúde), relatórios preditivos de lotação e modelos de Machine Learning (via **Amazon SageMaker**). | Amazon S3 (Data Lake) e MSK para detecção de anomalias em tempo real |

### 4. Event Stream (O Sistema Nervoso)
O desacoplamento completo e a arquitetura reativa são viabilizados pelo **Amazon MSK (Managed Streaming for Apache Kafka)**.
*   **Comunicação Assíncrona baseada em Coreografia**: Em vez de microsserviços chamarem uns aos outros diretamente de forma síncrona via HTTP (o que criaria acoplamento temporal e propagação de falhas), eles publicam eventos de domínio no MSK.
*   **Resiliência Máxima**: Se o serviço `AI & Analytics` estiver temporariamente fora do ar para atualização ou sobrecarregado, os eventos persistem nos tópicos do Kafka e serão consumidos assim que o serviço se reestabelecer, eliminando perda de dados.
*   **Principais Tópicos**:
    *   `patient-events`: Alterações cadastrais e prontuários.
    *   `order-lifecycle`: Eventos de criação, coleta, processamento e conclusão de exames.
    *   `traceability-logs`: Logs detalhados de auditoria.

### 5. Data Stores (Persistência & Backup)
Seguindo o padrão de design *Database-per-Service*, cada serviço possui acesso exclusivo à sua respectiva base de dados para evitar acoplamento no nível do banco.

*   **Amazon RDS (PostgreSQL)**:
    *   Armazena os dados transacionais estruturados altamente relacionais (perfis de pacientes, pedidos médicos cadastrados, prontuários formais e registros de auditoria).
    *   Configurado em **Multi-AZ** para replicação síncrona e failover automático de fração de segundos em caso de desastre físico de um datacenter AWS.
*   **Amazon S3 (Simple Storage Service)**:
    *   Data Lake durável de alta performance (durabilidade de 99.999999999% - 11 9s) utilizado para armazenar dados não estruturados massivos como arquivos PDF de receitas, imagens médicas de alta resolução (ex: exames de Raio-X, Tomografias no padrão DICOM), relatórios preditivos gerados e logs de auditoria.
    *   Utiliza políticas de ciclo de vida (**S3 Lifecycle Policies**) para transicionar automaticamente arquivos antigos para classes mais baratas como *S3 Glacier*, reduzindo drasticamente custos operacionais de longo prazo.
*   **EBS Snapshots**:
    *   Backups automáticos e incrementais dos volumes de armazenamento conectados aos servidores/containers das aplicações, salvos diretamente no S3. Isso garante uma estratégia sólida de **Disaster Recovery (DR)** com baixo RPO (Recovery Point Objective) e RTO (Recovery Time Objective).

### 6. Observabilidade, Segurança & Governança
Essencial para manter a conformidade regulatória de saúde e a estabilidade da plataforma em ambientes produtivos complexos:

*   **Amazon CloudWatch**:
    *   **Logs**: Centralização de todos os logs gerados pelas aplicações e containers através do CloudWatch Logs Agent.
    *   **Metrics**: Monitoramento de recursos de infraestrutura (CPU, Memória, IOPS do RDS, latência de rede) e métricas de negócio (pedidos de exames criados por minuto).
    *   **Alarms**: Alertas configurados via CloudWatch Alarms integrados ao **Amazon SNS** (Simple Notification Service) para notificar o time de engenharia via Slack ou PagerDuty em caso de falhas ou anomalias de performance.
*   **AWS X-Ray**:
    *   Permite rastrear (**Distributed Tracing**) o caminho exato de uma requisição ponta a ponta pelos microsserviços.
    *   *Caso de Uso*: Se um médico tenta consultar um exame e a requisição demorar mais do que o esperado, o X-Ray cria um gráfico de rastreamento mostrando o tempo gasto em cada etapa (API Gateway -> Order Service -> Kafka -> Banco RDS), permitindo localizar o exato gargalo em segundos.
*   **AWS IAM (Identity and Access Management)**:
    *   Controla rigorosamente o acesso a todos os recursos da AWS utilizando o **Princípio do Menor Privilégio (Least Privilege)**.
    *   Cada microsserviço possui uma *IAM Execution Role* específica. O `Patient Service` tem permissão de leitura/escrita no seu banco PostgreSQL e na sua pasta do S3, mas não tem permissão para acessar os dados ou recursos de outros microsserviços sem autorização prévia.

---

## 🔄 Fluxo de Dados de Ponta a Ponta

Para entender a dinâmica da plataforma, veja o passo a passo de como a informação trafega no sistema:

```
[Paciente/Médico] 
       │ (1. Requisição HTTPS)
       ▼
 [AWS API Gateway] ──(2. Autentica & Aplica Rate Limit)──► [AWS Cognito / IAM]
       │
       │ (3. Roteia para o serviço responsável)
       ▼
 [Order Service] ──(4. Grava no Banco)──► [PostgreSQL (RDS)]
       │
       │ (5. Publica Evento: "OrderCreated")
       ▼
 [Amazon MSK (Kafka)]
       │
       ├─────────────────────────────────┐
       │ (6. Consome em Tempo Real)      │ (6. Consome em Tempo Real)
       ▼                                 ▼
[Traceability Service]            [AI & Analytics]
       │                                 │
       │ (7. Inicia rastreio do ciclo)   │ (7. Executa modelo preditivo)
       ▼                                 ▼
[Grava Auditoria (RDS)]            [Gera Alertas Clínicos / S3]
```

1.  **Acesso Seguro**: O médico acessa a plataforma via Web HTTPS e emite um pedido de exame de sangue para o paciente.
2.  **Validação de Entrada**: O **API Gateway** recebe a requisição, valida o token JWT do médico via **Cognito**, verifica as regras do WAF para prevenir ataques e direciona a chamada para o **Order Service**.
3.  **Persistência Local**: O **Order Service** processa a requisição, grava o pedido no banco de dados estruturado **PostgreSQL (RDS)** e anexa arquivos complementares de instruções clínicas no **Amazon S3**.
4.  **Disparo do Evento**: Assim que o pedido é salvo, o **Order Service** publica um evento contendo o ID do pedido, ID do paciente e detalhes do exame no tópico `order-lifecycle` do **Amazon MSK (Kafka)**.
5.  **Reação Desacoplada**:
    *   O **Traceability Service** está escutando o tópico, consome o evento `OrderCreated` e inicia o registro do histórico ("Coleta pendente", "Em trânsito para o laboratório").
    *   O **AI & Analytics** consome o mesmo evento e processa os dados clínicos históricos do paciente contra um modelo de Machine Learning, verificando se há riscos de reações graves ou se é necessário emitir um alerta urgente de saúde.
6.  **Observabilidade**: Todo o caminho percorrido por essa requisição é envelopado com um `Trace ID` gerenciado pelo **AWS X-Ray**. Os arquivos de logs de execução e métricas de resposta são exportados instantaneamente para o **Amazon CloudWatch**.

---

## 🌟 Benefícios e Boas Práticas AWS Adotadas

*   **Desacoplamento Completo**: O uso do Apache Kafka (MSK) como barramento de eventos central evita gargalos comuns em chamadas síncronas HTTP, aumentando a resiliência do ecossistema.
*   **Alta Disponibilidade (HA)**: Toda a arquitetura foi desenhada para operar de forma multi-datacenter (Multi-AZ na AWS), garantindo que a queda de uma zona de disponibilidade da AWS não cause indisponibilidade dos serviços ou do banco de dados.
*   **Elasticidade Inteligente**: Utilização de Auto Scaling nos containers ECS/EKS. Quando a demanda por agendamentos ou análises clínicas sobe, o sistema provisiona novas instâncias automaticamente e as reduz quando a demanda diminui, otimizando o custo financeiro.
*   **Segurança Robusta (Conformidade em Saúde)**: Criptografia de ponta a ponta (dados em trânsito com TLS e dados em repouso no S3 e RDS usando chaves customizadas do **AWS KMS**). Proteção e isolamento de dados pessoais por microsserviços.

---
*Desenvolvido como projeto prático focado em arquitetura corporativa em nuvem na AWS.*
