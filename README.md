# Projeto Final - DevOps Tools (UVV)

Projeto prático da disciplina de **DevOps Tools** da **Universidade Vila Velha (UVV)**, ministrada pelo **Prof. Renato Sousa Botacim**.

**Integrantes:**
* João Pedro Rodrigues Vieira
* Davi de Luca
* Pedro Henrique Martins

O projeto consiste em subir uma stack completa de observabilidade e monitoramento em contêineres Docker para a aplicação web **QuickPizza**, integrando coleta de métricas via **cAdvisor** e **Prometheus**, dashboards visuais no **Grafana**, monitoramento de disponibilidade no **Uptime Kuma** e envio de alertas automáticos para o **Discord**.

---

## 1. Arquitetura da Solução

Abaixo está o fluxo de comunicação entre os serviços da stack:

```mermaid
flowchart TD
    User["Usuário / Navegador"] -->|Acessa Web :3333| QP["QuickPizza Web (:3333)<br/><i>Endpoints: /, /health, /metrics</i>"]
    JMeter["Apache JMeter<br/>(150 threads x 10 loops)"] -->|Teste de Carga| QP

    CAD["cAdvisor (:8080)"] -->|Coleta CPU, RAM e Rede| QP
    PROM["Prometheus (:9090)"] -->|Scrape /metrics (5s)| QP
    PROM -->|Scrape /metrics (5s)| CAD
    PROM -->|Scrape (5s)| PROM

    GRAF["Grafana (:3000)"] -->|Consulta PromQL| PROM

    UK["Uptime Kuma (:3001)"] -->|Checa /health (20s)| QP
    UK -->|Notificação Webhook| Discord["Canal de Alertas no Discord"]
```

---

## 2. Serviços e Tecnologias

Todos os serviços rodam conteinerizados e conectados através da rede bridge `observability_net`:

| Serviço | Imagem | Porta Host | Descrição |
| :--- | :--- | :---: | :--- |
| **quickpizza** | `quickpizza:custom` | `3333` | Aplicação web oficial da Grafana (Go + Svelte), limitada a 1 CPU e 2 GB de RAM. Possui os endpoints `/`, `/health` (retornando HTTP 200) e `/metrics` (métricas da aplicação). |
| **cadvisor** | `gcr.io/cadvisor/cadvisor:v0.49.1` | `8085` | Coleta métricas de uso de hardware e contêineres (CPU, memória RAM, tráfego de rede Rx/Tx e status). |
| **prometheus** | `prom/prometheus:v2.51.0` | `9090` | Servidor TSDB que realiza o scraping das métricas a cada 5 segundos dos alvos `quickpizza`, `cadvisor` e dele mesmo. |
| **grafana** | `grafana/grafana:10.4.0` | `3000` | Plataforma de visualização com datasource Prometheus e dashboard customizado provisionados automaticamente. |
| **uptime-kuma** | `louislam/uptime-kuma:1` | `3001` | Monitor de disponibilidade que verifica o endpoint `http://quickpizza:3333/health` a cada 20 segundos e dispara notificações para o Discord. |

---

## 3. Estrutura de Diretórios

```text
devops-quickpizza/
├── .env.example                       # Modelo de variáveis de ambiente
├── .gitignore                         # Arquivos ignorados pelo Git (.env, logs, etc.)
├── docker-compose.yml                 # Definição e orquestração de todos os serviços
├── README.md                          # Instruções e documentação dos testes
├── quickpizza/
│   ├── Dockerfile                     # Imagem distroless estática da aplicação
│   └── quickpizza-bin                 # Binário compilado da aplicação QuickPizza
├── prometheus/
│   └── prometheus.yml                 # Configuração de scraping a cada 5 segundos
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasource.yml         # Provisionamento do Prometheus no Grafana
│       └── dashboards/
│           ├── dashboard.yml          # Provedor do dashboard
│           └── quickpizza.json        # Dashboard com CPU, RAM, Rede e Requisições
└── jmeter/
    ├── quickpizza_test_plan.jmx       # Plano de teste de carga (150 threads x 10 loops)
    ├── results.csv                    # Resultado bruto da execução do JMeter
    └── report_cadvisor/               # Relatório HTML gerado pelo teste
```

---

## 4. Como Executar o Projeto

### Pré-requisitos
* Docker instalado (v24+ ou superior)
* Docker Compose (v2+)

### Passo 1: Configurar as variáveis de ambiente
Copie o arquivo `.env.example` para `.env`:
```bash
cp .env.example .env
```

Edite o `.env` se desejar alterar o Webhook do Discord ou senhas do Grafana:
```ini
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/SEU_ID/SEU_TOKEN_AQUI
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=sua_senha_aqui
```

> **Atenção à segurança:** O arquivo `.env` real contém dados sensíveis e está incluído no `.gitignore`, não sendo enviado ao repositório Git.

### Passo 2: Subir os contêineres
Inicie todos os serviços em segundo plano:
```bash
docker compose up -d
```

Verifique se todos os contêineres subiram corretamente:
```bash
docker compose ps
```

### Passo 3: Acessar as interfaces

* **QuickPizza Web:** http://localhost:3333
* **QuickPizza Health:** http://localhost:3333/health
* **QuickPizza Metrics:** http://localhost:3333/metrics
* **Grafana:** http://localhost:3000 (Login: `admin` / Senha: `admin`)
* **Uptime Kuma:** http://localhost:3001 (Login: `admin` / Senha: `admin123`)
* **Prometheus:** http://localhost:9090
* **cAdvisor:** http://localhost:8085

---

## 5. Cenários de Teste Realizados

### Cenário 1: Teste de Indisponibilidade (Falha)
1. O contêiner da aplicação foi parado manualmente:
   ```bash
   docker stop quickpizza
   ```
2. O Uptime Kuma detectou a falha no intervalo seguinte de 20s (`connect EHOSTUNREACH 172.18.0.3:3333`) e registrou o incidente como `DOWN`.
3. Uma notificação de alerta de queda foi enviada automaticamente ao canal do Discord via Webhook.

---

### Cenário 2: Teste de Recuperação
1. O contêiner foi iniciado novamente:
   ```bash
   docker start quickpizza
   ```
2. O Uptime Kuma realizou nova checagem e identificou o retorno do endpoint `/health` com status `200 OK`.
3. Uma notificação de recuperação do serviço foi enviada ao canal do Discord.

---

### Cenário 3: Teste de Carga com Apache JMeter
Foi executado um teste de estresse contra a aplicação utilizando Apache JMeter com os seguintes parâmetros:
* **Usuários simultâneos (Threads):** 150
* **Loop Count (iterações por thread):** 10
* **Total de requisições:** 1.500 requisições HTTP GET na rota `/`

Comando utilizado para rodar via contêiner:
```bash
docker run --rm --net=host \
  -v $(pwd)/jmeter:/jmeter \
  justb4/jmeter -n \
  -t /jmeter/quickpizza_test_plan.jmx \
  -l /jmeter/results.csv \
  -e -o /jmeter/report_cadvisor
```

**Resultados obtidos:**
* **Total de requisições:** 1.500
* **Erros:** 0 (0.00%)
* **Throughput (Vazão):** ~326 requisições por segundo
* **Tempo médio de resposta:** 4,08 ms
* **Tempo mediano de resposta:** 2,00 ms
* **Percentil 95 (p95):** 10,00 ms
* **Percentil 99 (p99):** 47,90 ms

**Comportamento no Grafana:**
Durante a execução do teste, o painel do Grafana registrou o aumento na taxa de requisições por segundo e uma elevação correspondente no consumo de CPU e tráfego de rede, mantendo-se estritamente dentro dos limites configurados (1 CPU e 2 GB de memória RAM).

---

## 6. Comandos Úteis

* **Ver logs dos serviços:**
  ```bash
  docker compose logs -f
  ```
* **Parar a stack mantendo os dados:**
  ```bash
  docker compose stop
  ```
* **Destruir os contêineres e redes:**
  ```bash
  docker compose down
  ```
