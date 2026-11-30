# Lab 01 — Configuração e Troubleshooting de Rede Doméstica (Cisco Packet Tracer)

**Curso:** Cisco NetAcad — Conceitos Básicos de Redes (Módulo 4)  
**Ferramenta:** Cisco Packet Tracer  
**Foco prático:** Cabeamento WAN/LAN, DHCP, Wi-Fi (WLAN), DNS e Troubleshooting N1/NOC

---

## 🎯 Objetivo
Montar, configurar e validar uma rede doméstica conectada à Internet, integrando dispositivos cabeados e sem fio:

`Internet (ISP/Cloud)` ↔ `Cable Modem` ↔ `Wireless Router` ↔ `Office PC (Ethernet)` + `Wireless Laptop (Wi-Fi)`

---

## 🛠️ Atividades Realizadas
- **Camada Física (Cabeamento):**
  - Conexão **Coaxial** entre a nuvem do provedor (ISP) e o **Cable Modem**.
  - Conexão **Ethernet (Copper Straight-Through)** entre o **Cable Modem** e a porta **Internet (WAN)** do **Wireless Router**, além da conexão LAN para o **Office PC**.
- **Configuração de Rede:**
  - Atribuição dinâmica de endereços IP e DNS via **DHCP**.
  - Configuração e associação do **Wireless Laptop** à rede sem fio (SSID / autenticação).
- **Validação de Conectividade:**
  - Teste de resolução de nomes (DNS) e acesso HTTP ao servidor interno/externo `skillsforall.srv` a partir das estações de trabalho.

---

## 🔍 Troubleshooting Realizado (Registro de Incidente)

| Campo | Detalhes |
| :--- | :--- |
| **Sintoma** | Ao tentar acessar `http://skillsforall.srv` no navegador do **Wireless Laptop**, foi retornado o erro `Host Name Unresolved`. |
| **Investigação** | Executado `ipconfig /all` no Command Prompt do laptop. A interface `Wireless0` apresentava `IPv4 Address: 0.0.0.0`, `Default Gateway: 0.0.0.0` e `DNS Servers: 0.0.0.0`. |
| **Causa Raiz** | A estação sem fio não havia recebido configuração IP/DNS válida via DHCP do roteador wireless. |
| **Resolução** | Verificada a associação da interface `Wireless0` ao roteador e renovada a concessão DHCP (`ipconfig /renew`). |
| **Validação** | Interface recebeu IPv4, gateway e DNS válidos; acesso a `skillsforall.srv` concluído com sucesso. |

---

## 📸 Evidências

### Topologia Final
![Topologia da Rede Doméstica](./img/topologia.png)

### Validação de Conectividade (`ipconfig /all` / Acesso Web)
![Evidência de Conectividade](./img/evidencia.png)

---

## 📂 Arquivos do Lab
- [`home-network.pkt`](./home-network.pkt) *(arquivo do Cisco Packet Tracer — ajuste o nome se salvou como `.pka`)*
