<div align="center">

# 🔐 FortiGate FSSO con Active Directory

### Inicio de sesión único sin agente (Poll Active Directory Server)

![Autor](https://img.shields.io/badge/Autor-Miguel_Ramirez_Meli-0A66C2?style=for-the-badge)
![LabHome](https://img.shields.io/badge/LabHome-GNS3-6f42c1?style=for-the-badge)

![FortiGate](https://img.shields.io/badge/FortiGate-v8.0.3-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-Active_Directory-0078D4?style=for-the-badge)
![Windows Client](https://img.shields.io/badge/Windows-Cliente-00A4EF?style=for-the-badge)
![VMware](https://img.shields.io/badge/VMware-Workstation-607078?style=for-the-badge&logo=vmware&logoColor=white)

</div>

---

## 📋 Índice

1. [Topología y datos](#-topología-y-datos)
2. [FortiGate: interfaces y DHCP](#-1-fortigate-interfaces-y-dhcp)
3. [Windows Server: red y dominio](#-2-windows-server-red-y-dominio)
4. [Active Directory: OU, usuarios y grupo](#-3-active-directory-ou-usuarios-y-grupo)
5. [Windows Server: firewall y auditoría](#-4-windows-server-firewall-y-auditoría)
6. [FortiGate: LDAP](#-5-fortigate-ldap)
7. [FortiGate: conector FSSO](#-6-fortigate-conector-fsso)
8. [FortiGate: grupo FSSO](#-7-fortigate-grupo-fsso)
9. [FortiGate: políticas](#-8-fortigate-políticas-3-reglas)
10. [Windows Cliente](#-9-windows-cliente)
11. [Pruebas](#-10-pruebas)

---

## 🗺️ Topología y datos

```text
                     Internet
                        │
                   port1 (WAN)
                  ┌───────────┐
                  │ FortiGate │
                  └─┬───────┬─┘
      port2 20.13.67.1     port3 30.13.67.1
                  │               │
          Windows Server    Windows Cliente
            20.13.67.2      30.13.67.10 (DHCP)
```

| Dato | Valor |
|---|---|
| Dominio | `miguelrm.local` |
| NetBIOS | `MIGUELRM` |
| OU | `fsso` |
| Cuenta de servicio | `svcfsso` |
| Usuario de prueba | **Miguel Prueba** (inicio de sesión: `prueba`) |
| Grupo de AD | `FSSO-Internet` |
| Grupo en FortiGate | `GRP-FSSO` |

---

## 🌐 1. FortiGate: interfaces y DHCP

📍 **Network → Interfaces**

| Interfaz | Alias | IP / Máscara | Acceso administrativo | DHCP Server |
|---|---|---|---|---|
| `port1` | WAN | DHCP | según tu gestión | No |
| `port2` | ServidorWindows | `20.13.67.1/24` | PING | No |
| `port3` | WindowsClientes | `30.13.67.1/24` | PING | **Sí** |

📍 **port3 → DHCP Server**

| Campo | Valor |
|---|---|
| Address range | `30.13.67.10-30.13.67.254` |
| Netmask | `255.255.255.0` |
| Default gateway | Same as Interface IP |
| DNS server | **Specify** → solo `20.13.67.2` |

> ⚠️ No agregues `8.8.8.8` como segundo DNS del cliente.

---

## 🖥️ 2. Windows Server: red y dominio

### 2.1 IP fija

📍 **Win + R → `ncpa.cpl` → Propiedades → IPv4**

| Campo | Valor |
|---|---|
| IP | `20.13.67.2` |
| Máscara | `255.255.255.0` |
| Puerta de enlace | `20.13.67.1` |
| DNS preferido | `127.0.0.1` |

### 2.2 Dominio (si aún no existe)

| Paso | Dónde | Acción |
|---|---|---|
| 1 | Server Manager → **Manage → Add Roles and Features** | Marcar **Active Directory Domain Services** e instalar |
| 2 | Server Manager → 🚩 notificaciones | **Promote this server to a domain controller** |
| 3 | Deployment Configuration | **Add a new forest** → `miguelrm.local` |
| 4 | Asistente | Poner contraseña DSRM → Next → **Install** |

### 2.3 Reenviador DNS

📍 **Win + R → `dnsmgmt.msc`**

| Paso | Acción |
|---|---|
| 1 | Clic derecho en el servidor → **Properties** |
| 2 | Pestaña **Forwarders** → **Edit** |
| 3 | Agregar `8.8.8.8` → **OK** |

---

## 👥 3. Active Directory: OU, usuarios y grupo

📍 **Win + R → `dsa.msc`**

| # | Crear | Dónde | Configuración |
|---|---|---|---|
| 1 | OU `fsso` | Clic derecho en `miguelrm.local` → New → Organizational Unit | Nombre: `fsso` |
| 2 | Usuario de servicio | Clic derecho en `fsso` → New → User | Full name `svc_fsso`, logon **`svcfsso`**, ✅ Password never expires |
| 3 | Permiso | `svc_fsso` → Member Of → Add | **Domain Admins** |
| 4 | Grupo | Clic derecho en `fsso` → New → Group | `FSSO-Internet`, **Global**, **Security** |
| 5 | Usuario de prueba | Clic derecho en `fsso` → New → User | Full name `Miguel Prueba`, logon `prueba`, ❌ *User must change password at next logon* |

> 📌 Todavía **no** agregues `prueba` al grupo. Primero se prueba el bloqueo.

---

## 🛡️ 4. Windows Server: firewall y auditoría

### 4.1 Reglas de firewall

📍 **Win + R → `wf.msc` → Inbound Rules**

| # | Filter by Group | Acción |
|---|---|---|
| 1 | **Remote Event Log Management** | `Ctrl + A` → **Enable Rule** |
| 2 | **File and Printer Sharing** | `Ctrl + A` → **Enable Rule** |

✅ Todas deben quedar en **Enabled: Yes**.

### 4.2 Auditoría de inicios de sesión

📍 **Win + R → `gpmc.msc` → Domain Controllers → Default Domain Controllers Policy → Edit**

📍 **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**

| Categoría | Directiva | Marcar |
|---|---|---|
| Logon/Logoff | **Audit Logon** | ✅ Success |
| Account Logon | **Audit Kerberos Authentication Service** | ✅ Success |

### 4.3 Aplicar

| Paso | Acción |
|---|---|
| 1 | **Win + R → `gpupdate /force`** |
| 2 | 🔄 **Reiniciar el servidor** |

---

## 🔗 5. FortiGate: LDAP

📍 **User & Authentication → LDAP Servers → Create New**

| Campo | Valor |
|---|---|
| Name | `AD-miguelrm` |
| Server IP/Name | `20.13.67.2` |
| Server Port | `389` |
| Common Name Identifier | `sAMAccountName` |
| Distinguished Name | `dc=miguelrm,dc=local` |
| Bind Type | **Regular** |
| Username | `svcfsso@miguelrm.local` |
| Password | la de `svcfsso` |
| Secure Connection | **Off** |

Guarda con **OK**. Si la pantalla muestra **STARTTLS / LDAPS** y no deja apagar el cifrado, ejecuta en la consola `>_`:

```bash
config user ldap
    edit "AD-miguelrm"
        set secure disable
        set port 389
    next
end
```

✅ Vuelve a abrirlo → **Test Connectivity** → **Successful**

---

## 📡 6. FortiGate: conector FSSO

📍 **Security Fabric → External Connectors → Create New → Endpoint/Identity → Poll Active Directory Server**

| Campo | Valor |
|---|---|
| Server IP/Name | `20.13.67.2` |
| User | `svcfsso` |
| Password | la de `svcfsso` |
| LDAP Server | `AD-miguelrm` |
| Enable polling | **On** |
| Users/Groups → Edit | Pestaña de grupos → `FSSO-Internet` → **Add Selected** |

Verificar (espera 1 minuto):

```bash
diagnose debug fsso-polling detail
```

✅ Resultado esperado: `AD Server Status(connected)`

---

## 🧩 7. FortiGate: grupo FSSO

📍 **User & Authentication → User Groups → Create New**

| Campo | Valor |
|---|---|
| Name | `GRP-FSSO` |
| Type | **Fortinet Single Sign-On (FSSO)** |
| Members | `CN=FSSO-Internet,OU=fsso,DC=miguelrm,DC=local` |

---

## 🚦 8. FortiGate: políticas (3 reglas)

📍 **Policy & Objects → Firewall Policy**

| Campo | Regla 1 | Regla 2 | Regla 3 |
|---|---|---|---|
| Name | `NAT(CLARO)` | `CLIENTES-AD` | `INTERNET-FSSO` |
| Incoming | `port2` | `port3` | `port3` |
| Outgoing | `port1` | `port2` | `port1` |
| Source | `all` | `all` | `all` |
| User/group | — | — | **`GRP-FSSO`** |
| Destination | `all` | `all` | `all` |
| Service | `ALL` | `ALL` | `ALL` |
| Action | ACCEPT | ACCEPT | ACCEPT |
| NAT | ✅ On | ❌ **Off** | ✅ On |

> 📌 La licencia de evaluación limita la cantidad de reglas: usa solo estas tres. No debe quedar otra regla que deje salir a `port3` sin grupo.

---

## 💻 9. Windows Cliente

### 9.1 Verificar la red

```cmd
ipconfig /renew
ipconfig /all
```

| Dato | Debe mostrar |
|---|---|
| Dirección IPv4 | `30.13.67.x` |
| Puerta de enlace | `30.13.67.1` |
| Servidores DNS | solo `20.13.67.2` |

### 9.2 Unir al dominio

| Paso | Dónde | Acción |
|---|---|---|
| 1 | **Win + R → `sysdm.cpl`** | Pestaña *Nombre de equipo* → **Cambiar** |
| 2 | Miembro de | **Dominio** → `miguelrm.local` |
| 3 | Credenciales | `MIGUELRM\Administrator` |
| 4 | Final | 🔄 Reiniciar |

---

## 🧪 10. Pruebas

### ❌ Prueba 1: usuario fuera del grupo

| Paso | Acción |
|---|---|
| 1 | Iniciar sesión con `MIGUELRM\prueba` |
| 2 | `ping 8.8.8.8` |
| ✅ Esperado | **Tiempo de espera agotado** (bloqueado) |

### ✅ Prueba 2: usuario dentro del grupo

| Paso | Dónde | Acción |
|---|---|---|
| 1 | Server → `dsa.msc` | `prueba` → Member Of → Add → `FSSO-Internet` |
| 2 | Cliente | **Cerrar sesión** y volver a entrar |
| 3 | Cliente → CMD | `ping 8.8.8.8` |
| 4 | Cliente → CMD | `nslookup google.com` |
| 5 | Cliente → navegador | Abrir `google.com` |

### 🔎 Verificación en FortiGate

📍 **Dashboard → Users & Devices → Firewall Users**

```bash
diagnose debug authd fsso list
```

Resultado esperado:

| Campo | Valor |
|---|---|
| IP | `30.13.67.10` |
| User | `prueba` |
| Groups | `CN=FSSO-Internet,OU=fsso,DC=miguelrm,DC=local` |
| MemberOf | `GRP-FSSO` |

---

## 🔒 Antes de usarlo fuera del laboratorio

| En el lab | En producción |
|---|---|
| LDAP 389 sin cifrar | **LDAPS 636** con certificado |
| `svcfsso` en Domain Admins | Cuenta con **permisos mínimos** |

---

<div align="center">

**Hecho por Miguel Ramirez Meli** 🧑‍💻 · **LabHome** 🏠

</div>
