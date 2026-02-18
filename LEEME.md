🐳 README — Sistema de Afiliación ERPNext (Docker + Portainer)

Este README describe cómo desplegar un sistema de afiliación técnica basado en ERPNext usando Docker Compose administrado desde Portainer.

El sistema está diseñado para un negocio de soporte técnico con afiliados que pagan abono mensual y reciben asistencia para sus equipos.

📦 Arquitectura del sistema

El sistema permite gestionar:

👤 Afiliados (clientes) - 💻 Equipos por afiliado - 🛠️ Servicios técnicos - 📅 Agenda semanal de técnicos

💰 Abono mensual automático - 🚫 Suspensión automática por mora (3 meses)

🐳 Deploy con Docker Compose (Portainer)

Este stack levanta: ERPNext, MariaDB, Redis, Nginx, Worker y scheduler

Compatible con Portainer (Stacks).

Contiene: 📄 docker-compose.yml

🚀 Instalación en Portainer

1-Entrar a Portainer
2-Ir a Stacks
3-Click en Add Stack
4-Nombre: erpnext
5-Pegar docker-compose.yml
6-Deploy stack
7-Esperar 3–5 minutos.

Abrir en navegador: http://IP_DEL_SERVIDOR:6363

⚙️ Configuración inicial ERPNext

Al ingresar por primera vez:
Crear sitio
Usuario admin
Moneda: ARS
Zona horaria: Argentina

🧩 Estructura funcional del sistema de afiliación
👤 1. AFILIADOS (clientes)

Cada afiliado se carga como:
Ventas → Customers → New

Campos recomendados:
Nombre, Dirección, Teléfono, DNI, Barrio/zona, Tipo de plan

➕ Campo personalizado obligatorio(Crear campo)
Tipo: Select
Nombre: estado_afiliado
Opciones:
Activo
Inactivo
Suspendido

--Permite bloquear morosos automáticamente.

💻 2. EQUIPOS DE CADA AFILIADO

Se gestionan como:

Assets (Activos)
Ruta: Bienes → Activos → Nuevo

Cada equipo = 1 activo.

Ejemplo categorías:
PC, Notebook, Impresora, Tablet, Celular, Cámara IP

Campos clave:
    Cliente dueño, Marca, Modelo, Serie, Ubicación, Observaciones, Historial técnico

Permitir activos existentes sin factura.

📏 Límite de equipos por afiliado (regla negocio)

Manual o automatizable:

Máximo por afiliado:
2 PC / Notebook + 1 impresora + 1 tablet + 1 celular + 1 cámara IP

Puede automatizarse con script server.

💰 3. ABONO MENSUAL AUTOMÁTICO

a-Usar módulo:

Subscriptions->Crear planes
Ventas → Subscription Plan

Ejemplo:

Afiliación Simple Mensual: $20.000

Afiliación Doble Mensual:$40.000

b-Asignar plan a afiliado

Ventas → Subscription → New

c-Seleccionar: Cliente, Plan, Fecha inicio

ERPNext generará:

Factura mensual automática
Recordatorios de pago
Historial deuda

🚫 3.1 Morosos (3 meses)

Ir a:

Ventas → Facturas de venta
Filtrar: No pagado

Si cliente debe 3 facturas:
→ Cambiar estado_afiliado a Inactivo

🤖 Automatización PRO (opcional)

Se puede crear script:

Si cliente debe 3 meses:
→ Cambiar a INACTIVO automático
→ Bloquear servicios técnicos

(Pedime el script y te lo genero listo)

🛠️ 4. SERVICIOS TÉCNICOS

Se usa:

Issue (ticket técnico)
Ruta: Soporte → Issue → Nuevo

Cada llamada genera ticket.

Campos: Cliente, Equipo, Técnico, Problema, Dirección, Prioridad, Fecha, Estados: Abierto, En proceso, Terminado, Cancelado

Queda historial completo por equipo.

👨‍🔧 5. TÉCNICOS

Cargar como:

Recursos Humanos → Employees

Datos: Nombre, Teléfono, Zona, Especialidad

📅 6. VISITAS A DOMICILIO

Opciones:

Maintenance Visit o Calendar + ToDo

Permite:

* Asignar técnico
* Programar fecha
* Ver agenda semanal
* Vista calendario

🔥 Flujo real de trabajo

Llama afiliado

Abrís ticket

Seleccionás cliente

Seleccionás equipo

Asignás técnico

Programás visita

Técnico repara

Cerrás ticket

Historial guardado

🧠 Mejoras futuras (recomendado)

Automatizaciones PRO:

* Bloquear afiliado si debe 3 meses

* Límite automático de equipos

* Recordatorio WhatsApp pago

* Mapa de técnicos

* App móvil técnicos

* Dashboard morosos

+ Botón “suspender afiliado”

🔐 Seguridad recomendada

* Cambiar contraseña admin

* Usar dominio propio

* Activar HTTPS (Traefik o Nginx proxy)

* Backups automáticos

💾 Backup

Volúmenes importantes:

mariadb_data, sites, logs

Backup sugerido diario.

🧑‍💻 Soporte y mejoras

Este sistema está preparado para:

✔ Servicios técnicos a domicilio
✔ Abono mensual
✔ Control de morosos
✔ Historial por equipo
✔ Agenda técnica