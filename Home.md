# Plano de Migração: Docker + Portainer → Kubernetes EKS AWS

## 1. OBJETIVO PRINCIPAL

**Migrar a infraestrutura atual** (2 servidores c5.2xlarge com Docker + Portainer manual) para **Kubernetes EKS AWS** com:
- ✅ Auto-scaling horizontal (HPA) e vertical (Cluster Autoscaler)
- ✅ Alta disponibilidade
- ✅ Redução de custos operacionais
- ✅ Automação de deployment
- ✅ Segurança e isolamento por namespace
- ✅ Monitoramento unificado

## 2. INFRAESTRUTURA ATUAL & CUSTOS

### A. Custo Hardware/Cloud Atual:
2 × c5.2xlarge (8 vCPUs, 16 GB RAM cada):

- Preço: ~$0.136/hora cada
- Mensal: ~$270 (2 × $135)

Total atual: $270/mês

### B. Custo Operacional (DevOps Manual):
Manutenção Docker + Portainer:

- 1 desenvolvedor senior: 20h/mês
- Custo/hora: $50 (salário + encargos)

Total: $1.000/mês

Atividades manuais:
✓ Gerenciar containers manualmente
✓ Backup/restore manual
✓ Scaling manual
✓ Troubleshooting complexo
✓ Updates manuais de segurança
✓ Configuração manual de rede

### C. Custo Total Atual:
Hardware: $270/mês
Operacional: $1.000/mês
TOTAL ATUAL: $1.270/mês

## 3. PROPOSTA EKS

### A. Arquitetura Kubernetes:
Cluster EKS com:

- 2 × m5.large (2 vCPUs, 8 GB RAM cada)

Total: 4 vCPUs, 16 GB RAM

```text
Namespaces:
├── production (apps reais)
├── sandbox (staging - 20% recursos)
├── monitoring (Prometheus/Grafana)
└── shared (ingress, cert-manager)
```

### B. Custo EKS Estimado:

- EKS Cluster: $73/mês (tarifa fixa)
- 2 × m5.large: 2 × $35 = $70/mês
- EBS Volumes: ~$20/mês (estimado)
- Load Balancer: ~$18/mês (ALB)

TOTAL EKS: ~$181/mês

### C. Custo Operacional Kubernetes:
Manutenção Kubernetes:

- 1 desenvolvedor: 5h/mês (75% redução)

Custo: $250/mês

Atividades automatizadas:
✓ Auto-scaling (HPA + Cluster Autoscaler)
✓ Rolling updates automáticos
✓ Self-healing automático
✓ Backup automático (Velero)
✓ Security patches automáticos
✓ Monitoring centralizado

### D. Custo Total Proposto:

- Infra EKS: $181/mês
- Operacional: $250/mês

TOTAL PROPOSTO: $431/mês

### E. ECONOMIA ANUAL:

- Custo atual: $1.270/mês = $15.240/ano
- Custo proposto: $431/mês = $5.172/ano

ECONOMIA: $839/mês = $10.068/ano (66% redução)

## 4. GRUPOS DE SERVIÇOS & RECURSOS

### GRUPO A: FRONTENDS LEVES (React SPA)
Serviços incluídos:
- clients-accounts
- clients-admin-canary
- clients-app
- observatorio-ofpnd-mapa

Características:
- Estáticos/SPA
- Pouca CPU, memória moderada
- Stateless

Recursos Production:
- `requests: {cpu: "10m", memory: "100Mi"}`
- `limits: {cpu: "100m", memory: "300Mi"}`

Recursos Sandbox (50%):
- `requests: {cpu: "5m", memory: "50Mi"}`
- `limits: {cpu: "50m", memory: "150Mi"}`

### GRUPO B: NEXTJS SSR (Pesado)
Serviços incluídos:
- bonde-public (principal)

Características:
- Server-side rendering
- CPU médio/alto, memória média
- Stateless com cache

Recursos Production:
- `requests: {cpu: "200m", memory: "600Mi"}`
- `limits: {cpu: "800m", memory: "1.2Gi"}`

Recursos Sandbox (25%):
- `requests: {cpu: "50m", memory: "200Mi"}`
- `limits: {cpu: "200m", memory: "400Mi"}`

### GRUPO C: APIS NODE.JS (Médio)
Serviços incluídos:
- api-accounts
- api-domains
- api-activists
- api-payments
- api-data
- bonde-actions-api
- observatorio-ofpnd-backend

Características:
- I/O bound, stateless
- CPU médio, memória média

Recursos Production:
- `requests: {cpu: "50m", memory: "200Mi"}`
- `limits: {cpu: "200m", memory: "500Mi"}`

Recursos Sandbox (40%):
- `requests: {cpu: "20m", memory: "100Mi"}`
- `limits: {cpu: "100m", memory: "250Mi"}`

### GRUPO D: API NOTIFICAÇÕES (Especial)
Serviços incluídos:
- api-notifications

Características:
- Maior uso de CPU (visto: 206m pico)
- Processamento assíncrono

Recursos Production:
- `requests: {cpu: "100m", memory: "200Mi"}`
- `limits: {cpu: "500m", memory: "500Mi"}`

Recursos Sandbox (40%):
- `requests: {cpu: "40m", memory: "100Mi"}`
- `limits: {cpu: "200m", memory: "250Mi"}`


### GRUPO E: SISTEMAS CORE (Pesados)
Serviços incluídos:
- api-graphql (Hasura)
- api-rest (Ruby)
- n8n (workflows)

Características:
- Alta CPU e/ou memória
- Stateful ou com muitas conexões

Recursos Production:
- api-graphql: `{req: "100m/800Mi", lim: "500m/1.5Gi"}`
- api-rest: `{req: "100m/500Mi", lim: "400m/1Gi"}`
- n8n: `{req: "50m/1Gi", lim: "500m/2Gi"}`

Recursos Sandbox (20-40%):
- api-graphql: `{req: "20m/200Mi", lim: "100m/500Mi"}`
- api-rest: `{req: "40m/200Mi", lim: "200m/500Mi"}`
- n8n: `{req: "20m/500Mi", lim: "200m/1Gi"}`

### GRUPO F: INGRESS/PROXY
Serviços incluídos:
- caddy (substituirá common-caddy e common-traefik)

Características:
- Leve CPU, memória moderada
- Alta disponibilidade crítica

Recursos Production:
- `requests: {cpu: "10m", memory: "500Mi"}`
- `limits: {cpu: "50m", memory: "800Mi"}`

Recursos Sandbox (50%):
- `requests: {cpu: "5m", memory: "100Mi"}`
- `limits: {cpu: "25m", memory: "200Mi"}`


### **GRUPO G: CMS/WORDPRESS**
Serviços incluídos:
- cms-nossas
- cms-eleicaodoano
- cms-votepeloclima
- observatorio-ofpnd-cms
- projetotrilhas-wordpress

Características:
- CPU baixa, memória média/alta
- Stateful com banco

Recursos Production:
- `requests: {cpu: "50m", memory: "500Mi"}`
- `limits: {cpu: "200m", memory: "1Gi"}`

Recursos Sandbox (40%):
- `requests: {cpu: "20m", memory: "200Mi"}`
- `limits: {cpu: "100m", memory: "500Mi"}`

### **GRUPO H: MONITORING/BI**
Serviços incluídos:
- metabase
- monitor-prometheus
- monitor-sendgrid-exporter

Características:
- Memória intensiva, CPU médio
- Data storage

Recursos Production:
- metabase: `{req: "100m/1.5Gi", lim: "500m/3Gi"}`
- prometheus: `{req: "100m/2Gi", lim: "500m/3Gi"}`

Recursos Sandbox (50%):
- metabase: `{req: "50m/1Gi", lim: "250m/2Gi"}`

## 5. CAPACITY PLANNING - 2× m5.large

### Total Requests Estimados:

PRODUÇÃO:
- CPU: ~1.24 vCPU
- RAM: ~9 GB

SANDBOX (20-50% da produção):
- CPU: ~0.37 vCPU
- RAM: ~2.5 GB

TOTAL:
- CPU: ~1.61 vCPU
- RAM: ~11.5 GB

### Capacidade dos Nodes:

2 × m5.large:
- Total: 4 vCPUs, 16 GB RAM
- Allocatable: ~3.5 vCPUs, ~14 GB RAM (após overhead)

UTILIZAÇÃO:
- CPU: 1.61 / 3.5 = 46%
- RAM: 11.5 / 14 = 82%

HEADROOM DISPONÍVEL:
- CPU: 54% (para scaling)
- RAM: 18% (monitorar de perto)

### Recomendação Adicional:

Considerar 3× m5.large se:

- RAM passar de 85% regularmente
- Necessitar de mais alta disponibilidade
- Prever crescimento > 20% nos próximos 3 meses

Custo adicional: +$35/mês


## 6. ROADMAP DE MIGRAÇÃO

### FASE 1: PREPARAÇÃO (Semanas 1-2)

- ✓ Criar cluster EKS (2× m5.large)
- ✓ Configurar VPC, subnets, segurança
- ✓ Setup ingress controller (AWS ALB)
- ✓ Configurar namespaces (prod, sandbox)
- ✓ Setup monitoring (Prometheus + Grafana)
- ✓ Configurar CI/CD pipeline

### FASE 2: MIGRAÇÃO SANDBOX (Semanas 3-4)

- ✓ Deploy serviços sandbox com recursos reduzidos
- ✓ Configurar ResourceQuotas para sandbox
- ✓ Testar auto-scaling em ambiente não crítico
- ✓ Validar monitoring e logs
- ✓ Treinar time no novo ambiente

### FASE 3: MIGRAÇÃO PRODUÇÃO (Semanas 5-8)

- ✓ Migração gradual por serviço (canary)
- ✓ Grupo A → Grupo B → Grupo C, etc.
- ✓ Configurar HPA para cada serviço
- ✓ Setup backup (Velero)
- ✓ Configurar disaster recovery

### FASE 4: OTIMIZAÇÃO (Semanas 9-12)

- ✓ Ajustar recursos baseado em monitoring
- ✓ Otimizar auto-scaling policies
- ✓ Reduzir custos onde possível
- ✓ Documentação completa
- ✓ Handover para time

## 7. RISK MITIGATION

Riscos Identificados:

1. RAM limitada (82% uso) → Monitorar de perto, considerar 3º node
2. Curva de aprendizado → Treinamento e documentação
3. Migração downtime → Migração gradual, rollback planejado
4. Custo imprevisto → Budget alerts, monitoring de custo

Mitigações:

- ✓ Rollback para Docker sempre possível
- ✓ Backup completo pré-migração
- ✓ Sandbox como ambiente de teste
- ✓ Monitoring intensivo nas primeiras semanas
- ✓ Budget alerts na AWS

## 8. KPIs DE SUCESSO

Técnicos:
- ✓ Uptime > 99.9%
- ✓ Latência p95 < 500ms
- ✓ Auto-scaling funcionando em < 3min
- ✓ Recovery Time Objective < 15min
- ✓ Recovery Point Objective < 1h

Operacionais:
- ✓ Redução tempo deploy: 60min → 5min
- ✓ Redução incidentes: 10/mês → 2/mês
- ✓ Redução manutenção: 20h/mês → 5h/mês

Financeiros:
- ✓ Redução custo infra: $270 → $181/mês
- ✓ Redução custo operacional: $1.000 → $250/mês
- ✓ ROI: 3 meses

## 9. PRÓXIMOS PASSOS IMEDIATOS

1. [x] Aprovação do plano com stakeholders
2. [x] Criar cluster EKS de prova de conceito
3. [x] Migrar 1-2 serviços não críticos para sandbox
4. [ ] Validar custos e performance
5. [ ] Ajustar plano se necessário
6. [ ] Executar migração completa
