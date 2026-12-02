# Help Desk con Power Automate

Herramienta configurada para centralizar las solicitudes de soporte del personal de Activa.

## Flujo general
1. **Solicitud:** el funcionario diligencia un formulario (Microsoft Forms).
2. **Registro:** Power Automate guarda el caso en una lista (SharePoint / Microsoft Lists).
3. **Notificación:** se envía correo / mensaje de Teams al equipo de soporte.
4. **Atención:** el caso se asigna y cambia de estado (Abierto → En proceso → Cerrado).
5. **Cierre:** se notifica al usuario la solución.

## Componentes
- Microsoft Forms
- SharePoint / Microsoft Lists
- Power Automate
- Outlook / Teams

## Mejoras pendientes
- [ ] Indicadores de tiempos de respuesta
- [ ] Encuesta de satisfacción al cerrar el caso
