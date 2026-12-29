# DEBITAR · Centro de Operaciones 3.0 — Operaciones

Rediseño de /v2/ centrado en Mi escritorio, tickets, agenda semanal, clientes, proyectos y Gantt. Se excluyen módulos personales y contables de la navegación.

- Registros guardados en `debitar_ops_3_focus_v1` (localStorage); importación inicial de datos operativos desde `debitar_ops_v2` sin alterar la clave anterior. No se copian credenciales ni finanzas al nuevo esquema.
- Respaldo JSON exportable e importación por identificador sin sobrescribir registros actuales. Sin sincronización entre equipos.
- Fecha límite a partir del día de trabajo o apertura, con días corridos o hábiles (lunes a viernes, no feriados).
- Avance de proyectos calculado por proporción de tareas cerradas; carta Gantt de tareas y proyectos con fechas.
- Google Calendar abre un borrador para confirmar manualmente.
- Service worker actualizado para uso offline tras primera carga.

La aplicación de la raíz y los scripts de la versión previa permanecen intactos. El cambio se limita a la ruta /v2/.
