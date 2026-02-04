# Autoría y Propósito
Este proyecto fue desarrollado íntegramente por Figueroa & Almazo para la materia de Estándares y métricas para el desarrollo de Software. El objetivo es centralizar la gestión académica y administrativa de la UPEMOR mediante una red interna segura.

# Metodología de Desarrollo
El sistema se rige bajo el Modelo V, asegurando que cada requisito funcional tenga una fase de verificación y validación correspondiente.

# Requisitos Clave (IEEE 830)
- Seguridad Perimetral (RNF1): Acceso restringido exclusivamente a la red institucional mediante validación de IP.
- Gestión de Roles: Perfiles diferenciados para Docentes, Servicios Escolares y Administradores.
- Módulo Académico (RF3/RF4): Consulta de horarios, cargas académicas y generación de listas de alumnos.
- Protección de Datos (RNF2): Cierre de sesión automático tras 15 minutos de inactividad.

# Arquitectura
El software utiliza el patrón Modelo-Vista-Controlador (MVC) para garantizar un desarrollo modular y facilitar el mantenimiento.

# Tecnologías
- Backend: PHP.
- Frontend: HTML, JS (FullCalendar), CSS.
- Base de Datos: SQL.



Protocolos: HTTPS/TLS para tráfico cifrado.