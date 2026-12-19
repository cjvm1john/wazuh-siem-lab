# 🛰️ Laboratorio SIEM con Wazuh

Laboratorio casero de monitoreo de seguridad con **Wazuh 4.14**: despliegue del servidor en una máquina virtual, instalación de un agente en un equipo Windows 11 y análisis de las vulnerabilidades detectadas, como lo haría un analista SOC de nivel 1.

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.7-005571?style=flat-square)
![SIEM](https://img.shields.io/badge/SIEM-XDR-1f6feb?style=flat-square)
![VirtualBox](https://img.shields.io/badge/VirtualBox-VM-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Windows 11](https://img.shields.io/badge/Agente-Windows_11-0078D6?style=flat-square&logo=windows11&logoColor=white)

---

## 🎯 Objetivos

- Desplegar un SIEM funcional en un entorno propio.
- Registrar un endpoint Windows y verificar que envía eventos.
- Usar el módulo de **detección de vulnerabilidades** para identificar software con CVE conocidos.
- Clasificar los hallazgos por severidad y definir prioridades de corrección.

---

## 🏗️ Arquitectura

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│  Equipo Windows 11 Pro       │        │  VM VirtualBox               │
│  (host físico)               │        │  Amazon Linux 2023           │
│                              │ 1514/  │                              │
│  Agente Wazuh  ──────────────┼─1515──►│  Wazuh 4.14.7 (OVA oficial)  │
│  ID 001                      │  TCP   │  - Manager                   │
│                              │        │  - Indexer                   │
│  Navegador ──────────────────┼─443───►│  - Dashboard                 │
└──────────────────────────────┘        └──────────────────────────────┘
                 Red local (adaptador puente)
```

| Componente | Detalle |
|---|---|
| Servidor | Wazuh 4.14.7, imagen OVA oficial |
| Virtualización | VirtualBox, adaptador en modo puente |
| Sistema del servidor | Amazon Linux 2023 |
| Endpoint monitoreado | Windows 11 Pro con agente Wazuh 4.14.7 |

---

## ⚙️ Implementación

1. Descarga e importación de la OVA oficial de Wazuh en VirtualBox.
2. Configuración de la red en modo puente para que la VM sea accesible desde la red local.
3. Acceso al dashboard web por HTTPS y cambio de credenciales por defecto.
4. Despliegue del agente en Windows 11 desde la opción **Deploy new agent** del dashboard.
5. Verificación del agente en estado **Active**.
6. Revisión del módulo **Vulnerability Detection**.

![Dashboard de Wazuh](capturas/01-dashboard.png)

![Agente Windows activo](capturas/02-agente-windows.png)

---

## 🔍 Resultados: detección de vulnerabilidades

Último análisis (diciembre 2026): **384 vulnerabilidades** en el equipo Windows 11.

| Severidad | Cantidad |
|---|---:|
| 🔴 Crítica | 0 |
| 🟠 Alta | 222 |
| 🟡 Media | 140 |
| 🟢 Baja | 18 |
| ⏳ Pendiente de evaluación | 4 |

![Resumen de vulnerabilidades](capturas/03-vulnerabilidades-resumen.png)

### Paquetes más afectados

| Paquete | Vulnerabilidades | % del total |
|---|---:|---:|
| **Adobe Acrobat DC** | **348** | **90.6 %** |
| Python 3.11.9 (64-bit) | 14 | 3.6 % |
| Oracle VirtualBox 7.2.8 | 10 | 2.6 % |
| pip | 5 | 1.3 % |
| setuptools | 3 | 0.8 % |

### Hallazgo principal: Adobe Acrobat DC desactualizado

- Versión instalada: **21.005.20060** (2021).
- Concentra **348 vulnerabilidades**: 206 altas, 129 medias y 13 bajas.
- Tiene CVE publicados **desde 2021 hasta 2026**, señal de que la aplicación lleva años sin actualizarse.

![Detalle de Adobe Acrobat DC](capturas/04-vulnerabilidades-detalle.png)

![Inventario de CVE de Adobe Acrobat DC](capturas/05-inventario-cve.png)

### Evolución entre análisis

| Fecha | Crítica | Alta | Media | Baja | Total |
|---|---:|---:|---:|---:|---:|
| Octubre 2026 | 1 | 213 | 136 | 17 | 367 |
| Diciembre 2026 | 0 | 222 | 140 | 18 | 380 (+4 pendientes) |

La vulnerabilidad crítica de octubre ya no aparece tras las actualizaciones del sistema, pero el total subió: se siguen publicando CVE nuevos para el software que no se actualiza. Esto muestra que **la gestión de vulnerabilidades es continua**, no una tarea de una sola vez.

---

## 🧭 Análisis y priorización (enfoque SOC)

| Prioridad | Acción | Impacto esperado |
|---|---|---|
| 1 | Actualizar Adobe Acrobat DC a la última versión, o desinstalarlo si no se usa | Elimina ~90 % de los hallazgos |
| 2 | Actualizar Python 3.11 y sus paquetes (pip, setuptools) | Corrige 22 hallazgos |
| 3 | Actualizar Oracle VirtualBox | Corrige 10 hallazgos |
| 4 | Revisar los 4 pendientes de evaluación | Completar la visibilidad del riesgo |

> Conclusión: una sola aplicación desactualizada concentra casi todo el riesgo del equipo. Priorizar **por aplicación** es mucho más eficiente que corregir CVE uno por uno.

---

## 📚 Lecciones aprendidas

- Un SIEM no solo sirve para alertas de ataques: también da **visibilidad del inventario de software y sus vulnerabilidades**.
- Priorizar por severidad **y por aplicación** es más eficiente que corregir CVE uno por uno.
- Con DHCP, la IP de la VM cambia y el agente pierde conexión. En un entorno real el servidor SIEM debe tener **IP fija**.
- Las reglas por defecto generan mucho ruido. Ajustar (tunear) las alertas es parte del trabajo diario de un analista.

---

## 🚀 Próximos pasos

- [ ] Actualizar Adobe Acrobat DC y documentar el antes y el después.
- [ ] Actualizar Python, pip, setuptools y VirtualBox.
- [ ] Asignar IP estática al servidor Wazuh.
- [ ] Ajustar reglas para reducir falsos positivos.
- [ ] Simular eventos (intentos de login fallidos, cambios de archivos) y documentar las alertas generadas.

---

## 👤 Autor

**John** · Analista de ciberseguridad junior · [Perfil de GitHub](https://github.com/cjvm1john) · [JVM Consultoría](https://cjvm1john.github.io/jvm-consultoria/)

> Laboratorio realizado en un entorno propio, con fines de aprendizaje.
