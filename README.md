# 🚀 Monitoramento no Azure com Azure Monitor

## 📌 Objetivo
Este projeto tem como objetivo demonstrar a configuração e uso do monitoramento no Microsoft Azure, com foco em máquinas virtuais (VMs), utilizando o Azure Monitor e seus recursos.

---

## ☁️ Conceitos Aprendidos

### 🔹 Azure Monitor
Serviço responsável por coletar, analisar e responder a dados de monitoramento.

- Métricas → dados numéricos (CPU, memória)
- Logs → dados detalhados de eventos
- Alertas → notificações baseadas em condições

---

### 🔹 Log Analytics Workspace
Recurso onde os dados de monitoramento são armazenados e analisados.

- Permite consultas com KQL
- Base para Azure Monitor, Sentinel e Defender

---

### 🔹 Alertas
Permitem detectar problemas automaticamente.

Componentes:
- Recurso (o que monitorar)
- Condição (quando disparar)
- Ação (quem notificar)
- Severidade (nível do problema)

---

### 🔹 Action Groups
Responsáveis por definir o que acontece quando um alerta é acionado:

- Envio de e-mail
- SMS
- Webhook
- Automação

---

### 🔹 Activity Log
Registra ações realizadas nos recursos:

- Criação
- Modificação
- Exclusão

---

## 🧪 Experiência Prática

Durante o laboratório, foi possível:

✔ Criar um Log Analytics Workspace  
✔ Monitorar máquinas virtuais  
✔ Criar alertas baseados em métricas  
✔ Configurar Action Groups para notificação  
✔ Consultar logs usando KQL  
✔ Utilizar o Activity Log para auditoria  

---

## 💡 Insights Importantes

- Azure Monitor permite monitoramento proativo
- Logs são essenciais para troubleshooting
- Métricas ajudam a acompanhar performance
- Alertas garantem resposta rápida a incidentes

---

## 📸 Evidências

*(Opcional: adicionar capturas de tela na pasta /images)*

---

## ✅ Conclusão
O monitoramento no Azure é essencial para garantir disponibilidade, desempenho e segurança dos recursos. Ferramentas como Azure Monitor e Log Analytics são fundamentais no ambiente corporativo.

---

## 📚 Referências

- https://learn.microsoft.com/azure/azure-monitor/
- https://learn.microsoft.com/azure/virtual-machines/monitor-vm
