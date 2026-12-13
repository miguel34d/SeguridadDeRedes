<div align="center">

# 📸 Evidencias: FortiGate FSSO con Active Directory

![Autor](https://img.shields.io/badge/Autor-Miguel_Ramirez_Meli-0A66C2?style=for-the-badge)
![LabHome](https://img.shields.io/badge/LabHome-GNS3-6f42c1?style=for-the-badge)
![FortiGate](https://img.shields.io/badge/FortiGate-v8.0.3-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-Server_%2B_Cliente-0078D4?style=for-the-badge)

</div>

## 🗺️ Topología

![Topología](capturas/00-topologia.png)

## Active Directory

### 01. Cuenta `svcfsso` y sus grupos (Domain Admins, FSSO-Internet)

![01-cuenta-servicio](capturas/01-cuenta-servicio.png)

### 02. Usuario **Miguel Prueba** (`prueba`) como miembro de `FSSO-Internet`

![02-usuario-prueba-en-grupo](capturas/02-usuario-prueba-en-grupo.png)

## Windows Server

### 03. Reglas *Remote Event Log Management* habilitadas

![03-firewall-event-log](capturas/03-firewall-event-log.png)

## FortiGate: LDAP y conector

### 04. Conexión LDAP **Successful**

![04-ldap-successful](capturas/04-ldap-successful.png)

### 05. Conector *Poll Active Directory Server*

![05-conector-poll-ad](capturas/05-conector-poll-ad.png)

### 06. `AD Server Status(connected)`

![06-polling-connected](capturas/06-polling-connected.png)

## FortiGate: grupo, políticas y DHCP

### 07. Grupo `GRP-FSSO` de tipo FSSO

![07-grupo-grp-fsso](capturas/07-grupo-grp-fsso.png)

### 08. Configuración de la regla `INTERNET-FSSO`

![08-politica-internet-fsso](capturas/08-politica-internet-fsso.png)

### 09. Lista con las 3 reglas

![09-lista-politicas](capturas/09-lista-politicas.png)

### 10. DHCP de `port3` con solo el DNS `20.13.67.2`

![10-dhcp-port3](capturas/10-dhcp-port3.png)

## Windows Cliente

### 11. Cliente en `miguelrm.local`, IP `30.13.67.10`

![11-cliente-ipconfig](capturas/11-cliente-ipconfig.png)

## Pruebas

### 12. **Miguel Prueba** (`prueba`) **fuera** del grupo: ping bloqueado

![12-sin-grupo-bloqueado](capturas/12-sin-grupo-bloqueado.png)

### 13. **Miguel Prueba** (`prueba`) **dentro** del grupo: ping responde

![13-con-grupo-ping](capturas/13-con-grupo-ping.png)

### 14. Resolución de nombres por el DNS del AD

![14-nslookup-dns-ad](capturas/14-nslookup-dns-ad.png)

### 15. Usuario `prueba` en el cliente y navegación

![15-navegador-cliente](capturas/15-navegador-cliente.png)

### 16. El FortiGate identifica a `prueba` en `30.13.67.10`

![16-fsso-logons](capturas/16-fsso-logons.png)

---
<div align="center"><b>Miguel Ramirez Meli</b> · <b>LabHome</b></div>

📘 [Ver la guía paso a paso](guia.md)
