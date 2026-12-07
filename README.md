# PC-CID · Red Corporativa Descentralizada con Enfoque en la Tríada CID

Repositorio de **configuraciones, diseño, pruebas y evidencias** del proyecto de ciberseguridad del Grupo 2 (Plan 3).

| | |
|---|---|
| **Curso** | Ciberseguridad · Universidad del Valle, Sede Pacífico |
| **Docente** | Cesar Yair Castro Murillo |
| **Caso** | Empresa agroindustrial · sede principal en Buenaventura, sedes en Cali y Guapi · 120 usuarios |
| **Procesos críticos** | Facturación, correo y portal de clientes |
| **Metodología** | Scrumban (sprints semanales + tablero Kanban con WIP) y estimación PERT |
| **Tablero** | Jira, espacio **PC-CID** (clave de tickets `CID-xx`) |

---

## 1. Equipo

| Integrante | Rol | Pilar CID | PC de trabajo |
|---|---|---|---|
| Fabian Panameño | Facilitador ágil (Scrum Master) · Perímetro: Edge, pfSense HA, VLAN, VPN, filtrado e IDS | Confidencialidad | PC-A |
| Brayan Ocoro | Responsable de producto (PO) · Servidores internos: SRV-1, SRV-2 y TrueNAS, respaldos y registro | Integridad | PC-B |
| Juan Jaramillo | Equipo técnico · DMZ (DMZ-1, DMZ-2), GESTIÓN, monitoreo, integridad de archivos y pruebas | Disponibilidad | PC-A |

---

## 2. Objetivo del repositorio

Este repositorio es la fuente única de verdad de lo que se implementa. Cada control declarado en el informe debe poder rastrearse así:

```
Historia de usuario (HU) → Tarea (TK) → Configuración → Caso de prueba (CP) → Evidencia (EV)
```

Si algo está en el informe y no tiene su configuración, su prueba y su evidencia aquí, se considera **no implementado**.

---

## 3. Laboratorio

El laboratorio se monta con 9 VM en 2 PCs de 16 GB (VirtualBox). Cada PC se construye por separado durante los sprints 1 y 2, con los mismos nombres de redes y el mismo direccionamiento. El **lunes 07/12** se unen con un cable Ethernet directo que lleva **solo la VLAN 20, sin etiqueta**.

| PC | Máquinas |
|---|---|
| **PC-A** | Edge, pfSense-1, pfSense-2, DMZ-1, DMZ-2, GESTIÓN, Cliente |
| **PC-B** | SRV-1, SRV-2, TrueNAS y pfSense de pruebas (gateway temporal de la VLAN 20; se retira al unir los PCs) |

**Zonas de red**

| VLAN | Zona |
|---|---|
| 10 | Usuarios |
| 20 | Servicios internos (base de datos, DNS, almacenamiento) |
| 30 | DMZ (portal y correo) |
| 40 | GESTIÓN (monitoreo, registro, autenticación) |
| 50 | _(completar según el plan de direccionamiento)_ |

El diagrama, el plan de direccionamiento y la matriz de flujos están en [`02-diseno/`](02-diseno/). Todo flujo no justificado en la matriz queda **denegado por defecto**.

---

## 4. Estructura del repositorio

> Estructura sugerida; ajustar si la carpeta real cambia.

```
.
├── README.md
├── 01-gestion/            Ficha de gestión, actas, backlog, riesgos, burndown, informe
├── 02-diseno/             Diagrama (archivo fuente), direccionamiento, matriz de flujos
├── 03-configuraciones/
│   ├── perimetro/         Edge, pfSense-1, pfSense-2 (reglas, VLAN, DHCP, CARP, VPN)
│   ├── servidores-internos/   SRV-1, SRV-2, TrueNAS (DNS, MySQL, ZFS, snapshots)
│   ├── dmz/               DMZ-1, DMZ-2 (HAProxy, Keepalived, correo)
│   ├── gestion/           GESTIÓN (rsyslog, Nagios, FreeRADIUS, AIDE)
│   └── plantilla-debian/  Endurecimiento de la plantilla base
├── 04-pruebas/            Casos de prueba CP-xx
├── 05-evidencias/         Evidencias EV-xx (capturas, registros, salidas de comandos)
├── 06-control-cambios/    Registros CC-xx
└── plantillas/            Plantillas de CP, EV y CC
```

---

## 5. Identificadores

| Prefijo | Significado | Ejemplo |
|---|---|---|
| `EP-xx` | Épica | EP-03 Perímetro y segmentación |
| `HU-xx` | Historia de usuario | HU-01 |
| `CID-xx` | Ticket en Jira | CID-13 |
| `TK-xx` | Tarea | TK-10 |
| `R-xx` | Riesgo | R-01 |
| `AV-xx` | Amenaza y vulnerabilidad | AV-01 |
| `CP-xx` | Caso de prueba | CP-01 |
| `EV-xx` | Evidencia | EV-01 |
| `CC-xx` | Control de cambios | CC-01 |

Regla práctica: el número de `CP` y `EV` coincide con el de su `HU` (HU-05 → CP-05 / EV-05).

---

## 6. Plan de entregas

| Sprint | Fechas | Alcance | Entrega |
|---|---|---|---|
| **Sprint 1** | 23 nov – 28 nov | Gestión inicial, repositorio, diseño de red, laboratorio en 2 PCs y perímetro en alta disponibilidad con sus VLAN | Sábado 28/11/2026 |
| **Sprint 2** | 30 nov – 5 dic | Servidores internos (PC-B) y servicios publicados en DMZ (PC-A), cada parte por separado, con cifrado y publicación controlada | Sábado 05/12/2026 |
| **Sprint 3** | 7 dic – 12 dic | Integración del laboratorio, acceso administrativo seguro, monitoreo, registro, filtrado, pruebas CID, informe y sustentación | Sábado 12/12/2026 (sustentación) |

El 08/12 (Inmaculada Concepción) se toma como festivo.

---

## 7. Trazabilidad: historias, pruebas y evidencias

| Jira | HU | Historia | Pilar | Prueba | Evidencia |
|---|---|---|---|---|---|
| CID-8 | HU-05 | Ficha de gestión | — | CP-05 | EV-05 |
| CID-9 | HU-06 | Tablero Scrumban y seguimiento | — | CP-06 | EV-06 |
| — | HU-07 | Repositorio Git y control de cambios | I | CP-07 | EV-07 |
| CID-10 | HU-08 | Registro de riesgos y amenazas | C/I/D | CP-08 | EV-08 |
| CID-11 | HU-09 | Diseño de red y direccionamiento | C | CP-09 | EV-09 |
| CID-12 | HU-10 | Preparar los 2 PCs y plantilla Debian | C | CP-10 | EV-10 |
| CID-13 | HU-01 | Segmentación con denegación por defecto | C | CP-01 | EV-01 |
| CID-14 | HU-11 | Perímetro con Edge, pfSense y VLAN | C/D | CP-11 | EV-11 |
| CID-15 | HU-12 | Alta disponibilidad del firewall | D | CP-12 | EV-12 |
| CID-16 | HU-13 | Autoridad certificadora interna | C | CP-13 | EV-13 |
| CID-17 | HU-20 | Publicación mínima y control entre zonas | C | CP-20 | EV-20 |
| CID-18 | HU-14 | DNS primario y secundario | I/D | CP-14 | EV-14 |
| CID-19 | HU-15 | Base de datos cifrada | C | CP-15 | EV-15 |
| CID-20 | HU-16 | Réplica MySQL verificada | I/C | CP-16 | EV-16 |
| CID-21 | HU-17 | TrueNAS con RAIDZ y snapshots | I/D | CP-17 | EV-17 |
| CID-22 | HU-18 | Réplica ZFS hacia SRV-2 | I/D | CP-18 | EV-18 |
| CID-23 | HU-04 | Portal en alta disponibilidad (HTTPS) | D | CP-04 | EV-04 |
| CID-24 | HU-19 | Correo seguro (SPF, DKIM, DMARC) | C/I | CP-19 | EV-19 |
| CID-25 | HU-21 | Conexión de los 2 PCs por cable | D | CP-21 | EV-21 |
| CID-26 | HU-22 | Acceso admin con VPN y doble factor | C | CP-22 | EV-22 |
| CID-27 | HU-23 | Filtrado web e IDS/IPS | C/D | CP-23 | EV-23 |
| CID-28 | HU-24 | Registro central y hora sincronizada | I | CP-24 | EV-24 |
| CID-29 | HU-25 | Monitoreo con alertas (Nagios) | D | CP-25 | EV-25 |
| CID-30 | HU-03 | Integridad de archivos (AIDE) | I | CP-03 | EV-03 |
| CID-31 | HU-02 | Restaurar respaldo con RTO y RPO | I/D | CP-02 | EV-02 |
| CID-32 | HU-26 | Promoción de la réplica de BD | D | CP-26 | EV-26 |
| CID-33 | HU-27 | Matriz de pruebas CID y evidencias | C/I/D | CP-27 | EV-27 |
| CID-34 | HU-28 | Informe final y sustentación | — | CP-28 | EV-28 |

C = Confidencialidad · I = Integridad · D = Disponibilidad

---

## 8. Flujo de trabajo

1. **Una rama por ticket**, nombrada con la clave de Jira:
   `feature/CID-13-denegacion-por-defecto`
2. **Commits enlazados al ticket** en el mensaje:
   `CID-13: agrega regla final de bloqueo con registro`
3. **Pull request obligatorio**, revisado por **otro integrante** (nunca por quien lo escribió). El PR enlaza el ticket y, si cambia una configuración, su registro `CC-xx`.
4. **Una historia pasa a Hecho** solo cuando tiene su configuración, su `CP` ejecutado y su `EV` guardada.
5. Todo cambio de IP, de nombre de red o de diseño se registra en `06-control-cambios/` para que los dos PCs no diverjan.

### Evidencias

- Nombre del archivo: `EV-13_denegacion-vlan10-a-bd_2026-11-27.png`
- Cada evidencia debe mostrar fecha y hora, la máquina donde se ejecutó y el resultado.
- Cada caso de prueba registra: pasos, resultado esperado, resultado obtenido y umbral.

---

## 9. Seguridad del repositorio

**Nunca** se suben al repositorio:

- Contraseñas, llaves privadas (SSH, TLS, cifrado de disco), tokens o semillas de doble factor.
- Exportaciones de pfSense (`config.xml`) con contraseñas sin retirar.
- Imágenes de VM exportadas (`.ova`, `.vdi`, `.vmdk`) ni discos cifrados.
- Capturas de pantalla donde se vean credenciales.

Sugerencia de `.gitignore` mínimo:

```gitignore
*.key
*.pem
*.p12
*.ova
*.vdi
*.vmdk
*.env
secrets/
```

Antes de cada pull request, el revisor busca secretos expuestos. Si se sube uno por error, se **rota** de inmediato y se registra en el control de cambios; borrarlo del último commit no basta.

---

## 10. Cómo contribuir

1. Toma un ticket del tablero y muévelo a **En curso** (límite WIP: 1 por integrante).
2. Crea tu rama, trabaja y guarda configuración, prueba y evidencia en sus carpetas.
3. Abre el pull request y pásalo a **Revisión/prueba** (límite WIP: 2).
4. Tras la aprobación y la prueba, pasa el ticket a **Hecho**.

---

## 11. Documentos relacionados

- Planificación Scrum (Excel): backlog, EDT, estimaciones PERT, matriz de riesgos, amenazas y vulnerabilidades, seguimiento y calendario.
- Informe final (Word y PDF), que se entrega el 12/12/2026.
