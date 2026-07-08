# Monitoramento de Infraestrutura

### Zabbix • Grafana • Hyper-V • SMTP

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em%20Produção-success?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Monitoring-Zabbix-red?style=for-the-badge&logo=zabbix"/>
  <img src="https://img.shields.io/badge/Dashboard-Grafana-orange?style=for-the-badge&logo=grafana"/>
  <img src="https://img.shields.io/badge/Virtualization-Hyper--V-blue?style=for-the-badge&logo=windows"/>
  <img src="https://img.shields.io/badge/OS-Ubuntu-E95420?style=for-the-badge&logo=ubuntu"/>
</p>

---

## 📸 Demonstração

### 🖥️ Monitoramento de Servidores

<p align="center">
  <img src="https://i.imgur.com/W96T2kV.png" width="900"/>
</p>

### 🖨️ Monitoramento de Impressoras

<p align="center">
  <img src="https://i.imgur.com/BqbBxdp.png" width="900"/>
  <img src="https://i.imgur.com/yBAV9Pf.png" width="900"/>

</p>

---

## 🧠 Sobre o Projeto

Este projeto tem como objetivo fornecer uma visão centralizada e em tempo real da infraestrutura de TI por meio do **Zabbix** e **Grafana**, permitindo o acompanhamento contínuo de servidores, serviços e impressoras.

Além do monitoramento tradicional, foi implementada uma integração utilizando **SMTP**, permitindo coletar e exibir automaticamente as informações de **porcentagem de toner** das impressoras, facilitando o acompanhamento do nível de suprimentos e o planejamento de reposições.

Com ele é possível acompanhar:

* 🖥️ Servidores (CPU, memória e uptime)
* 🧾 Serviços internos
* 🖨️ Impressoras de rede
* 🟢 Porcentagem de toner das impressoras (via SMTP)
* 📊 Indicadores de performance em tempo real

---

## 🏗️ Arquitetura da Solução

```mermaid
graph LR
    A[Servidores / Impressoras / Dispositivos] --> B[Zabbix]
    B --> C[Banco de Dados]
    C --> D[Grafana]
    D --> E[Dashboard Web]
```

---

## 🧩 Stack Tecnológica

| Tecnologia           | Função                                                         |
| -------------------- | -------------------------------------------------------------- |
| 🔴 **Zabbix**        | Monitoramento e coleta de dados                                |
| 🟠 **Grafana**       | Dashboards e visualização                                      |
| 🔵 **Hyper-V**       | Virtualização das máquinas                                     |
| 🟢 **Ubuntu Server** | Hospedagem do Grafana                                          |
| 📧 **SMTP**          | Coleta das informações de porcentagem de toner das impressoras |

---

## ⚙️ Funcionalidades

### 🖥️ Monitoramento de Servidores

* ✔ Status Online/Offline
* ✔ Uso de CPU
* ✔ Uso de memória
* ✔ Tempo de atividade (uptime)

### 🧾 Serviços Internos

* ✔ Servidor de arquivos
* ✔ Servidor de impressão
* ✔ Serviços corporativos

### 🖨️ Monitoramento de Impressoras

* ✔ Status em tempo real
* ✔ Endereço IP
* ✔ Número de série
* ✔ Localização
* ✔ Porcentagem de toner
* ✔ Coleta automática das informações via SMTP

---

## 🚀 Como Executar o Projeto

### 🔧 Pré-requisitos

* Hyper-V habilitado
* ISO Ubuntu Server
* Zabbix Appliance ou instalação manual
* Grafana

---

### 1️⃣ Criar as Máquinas Virtuais

* VM 1: **Zabbix Server**
* VM 2: **Ubuntu Server + Grafana**

---

### 2️⃣ Instalar o Grafana

```bash
sudo apt update
sudo apt install grafana -y
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

Acesse via navegador:

```
http://<IP_DO_SERVIDOR>:3000
```

---

### 3️⃣ Integrar Grafana com Zabbix

* Instalar o plugin Zabbix no Grafana
* Configurar o Data Source
* Conectar ao banco de dados do Zabbix

---

### 4️⃣ Configurar o Monitoramento das Impressoras

* Adicionar as impressoras ao Zabbix
* Configurar a coleta das informações de toner via SMTP
* Exibir os níveis de toner nos dashboards do Grafana

---

## 📊 Dashboards Disponíveis

* 📍 Visão geral da infraestrutura
* 🖥️ Servidores Hyper-V
* 🖨️ Impressoras por localização
* 🟢 Nível de toner das impressoras
* ⚡ Métricas de performance

---

## 🔐 Segurança

* 🔒 Ambiente interno controlado
* 🔒 Acesso autenticado ao Grafana
* 🔒 Monitoramento contínuo

---

## 📈 Roadmap

* [ ] Alertas via e-mail / Teams / Slack
* [ ] Monitoramento de rede (switches e roteadores)
* [ ] Containerização com Docker
* [ ] API para integração externa
* [ ] Dashboard público (read-only)

---

## ⭐ Destaques do Projeto

* 📊 Dashboard moderno e intuitivo
* ⚡ Monitoramento em tempo real
* 🖨️ Monitoramento do nível de toner das impressoras via SMTP
* 🔄 Alta escalabilidade
* 🔌 Fácil integração com novos dispositivos

---

## 📁 Estrutura do Repositório

```text
📦 monitoramento-infra
 ┣ 📂 assets
 ┃ ┣ 📄 servidores.png
 ┃ ┗ 📄 impressoras.png
 ┣ 📄 README.md
```

---

## 📜 Licença

Este projeto pode ser utilizado para fins educacionais e corporativos internos.
