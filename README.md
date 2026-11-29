Metodología de 12 principios creada para construir SaaS, APIs y microservicios portables, mantenibles y escalables en nube, establece una guía para reducir la fricción entre desarrolladores, dependencia de entornos y facilitar el escalamiento horizontal y vertical. Busca resolver problemas clásicos del software como: incorporación lenta de personas al equipo, despliegues frágiles, acoplamiento al entorno y escalado incomodo.

# Dependencies
Declarar y aislar explícitamente las dependencias y nunca asumir paquetes globales del sistema. Si todos los desarrolladores tienen las mismas dependencias y paquetes con las mismas versiones, se disminuye la posibilidad de errores por versión de dependencias, fricción entre proyectos con dependencias y versiones distintas y los ambientes quedan estandarizados.

# Config
Guardar la configuración que varia entre desligues fuera del código fuente, definiendo que configuración varia como las API keys, credenciales de bases de datos, tokens, URLs, puertos...etc. Jamas deben ir directamente en el código o subirse en el repositorio, en dado caso, deben rotar para que no sean un hueco de seguridad y así el código se ejecuta perfectamente en cada ambiente.

# Backing services
Tratar cada servicio externo como un recurso adjunto, no debe haber diferencia entre una base de datos local y una gestionada en nube si ambas se conectan por una URL o credenciales de configuración. si se cambia de servicio externo, solo se cambia la configuración y el código sigue igual.

# Dev/prod parity
Reducir la diferencia entre el entrono de desarrollo, entorno de pruebas y el entorno de producción. Esto mejora el tiempo de entrega de codigo, los devs participan mas cerca al entorno de produccion sin ponerlo en riesgo, con las mismas herramientas y servicios en desarrollo y se evita el tener cambios de ultimo minuto por diferencias en el funcionamiento local.
