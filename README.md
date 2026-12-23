# Control de serviciosdelsur.com.ar

Cada 5 minutos GitHub prueba que la web y la API de [serviciosdelsur.com.ar](https://serviciosdelsur.com.ar)
respondan (3 intentos, 30 s entre cada uno).

- **Si se cae:** abre el issue "La web está caída" y llega un email.
- **Cuando vuelve:** comenta la hora y cierra el issue.

Es público porque así GitHub no cobra los minutos. No tiene datos privados: solo la dirección
pública del sitio. Decisión: ADR `serviciosdelsur#0043` en el repo `serviciosdelsur`.
