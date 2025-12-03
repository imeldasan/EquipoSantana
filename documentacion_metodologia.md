📘 Modelo Híbrido Scrum + Espiral para el Proyecto
1. Introducción

El propósito de este documento es describir la integración de dos metodologías vistas en clase: Scrum y Espiral, formando un modelo híbrido para gestionar el desarrollo del proyecto.
Esta combinación permite aprovechar los beneficios de un enfoque iterativo, con control de riesgos y entregas continuas que mejoran el desarrollo del sistema.

2. Justificación de la elección del modelo híbrido
✔ Por qué usar Scrum

Scrum es adecuado para este proyecto porque:

Permite trabajar en ciclos cortos (sprints), lo cual facilita avanzar por partes.

Favorece la comunicación y la revisión constante del trabajo.

La retroalimentación continua mejora el producto final.

Es flexible a cambios solicitados por el cliente o profesor.

✔ Por qué usar Espiral

El Modelo Espiral fue elegido porque:

Gestiona riesgos en cada iteración.

Permite revisar soluciones preliminares antes de avanzar.

Es ideal cuando se mezclan hardware y software (como ESP32, sensores, web y base de datos).

Cada ciclo del espiral ayuda a corregir problemas tempranos.

✔ Por qué combinarlas

La combinación permite lo mejor de ambos mundos:

Scrum aporta organización, roles y entregas rápidas.

Espiral aporta análisis de riesgos y fases bien definidas.

Juntas aseguran un desarrollo más seguro, controlado y adaptable.

3. Aportes de cada metodología en el proyecto
🔹 Aportes de Scrum

Organización del trabajo en sprints.

Reuniones de seguimiento que detectan problemas rápido.

Definición clara de roles.

Incrementos funcionales del sistema en cada semana.

🔹 Aportes del Modelo Espiral

Evaluación de riesgos por componente (sensores, código, base de datos).

Validación técnica en cada ciclo.

Documentación de decisiones.

Correcciones tempranas antes de avanzar a la siguiente fase.

4. Aplicación del modelo híbrido al proyecto
📍 Fases del modelo híbrido

Cada ciclo del Espiral incluirá un Sprint de Scrum, organizado así:

🔵 Fase 1: Planificación (Espiral + Scrum Planning)

Definir objetivos del sprint.

Establecer tareas (Product Backlog → Sprint Backlog).

Identificar riesgos técnicos:

Fallos del ESP32.

Conexión WiFi inestable.

Lectura incorrecta del DHT11/humedad suelo.

Errores en la página web o base de datos.

🟣 Fase 2: Análisis y diseño (Espiral)

Diagramas del sistema.

Diseño del flujo de datos.

Selección de librerías y componentes.

🟢 Fase 3: Desarrollo (Scrum Sprint)

Programación de sensores en ESP32.

Implementación de la base de datos.

Desarrollo de la interfaz web o dashboard.

Pruebas de lectura y conexión.

Esta fase dura 1 semana por ciclo, siguiendo Scrum.

🟠 Fase 4: Evaluación y pruebas (Espiral + Scrum Review)

Pruebas funcionales.

Validación con el Product Owner (el profesor o el equipo).

Documentar problemas encontrados.

Decisiones sobre el siguiente ciclo.

5. Roles del equipo en Scrum

Product Owner: Prioriza requisitos y valida entregas.

Scrum Master: Facilita el proceso y resuelve bloqueos.

Equipo de Desarrollo: Programación de sensores, web, BD y documentación.

6. Entregables por Sprint / Ciclo del Espiral
Ciclo / Sprint	Entregable principal
Sprint 1	Diseño del sistema + prototipo básico
Sprint 2	Código de sensores ESP32 funcionando
Sprint 3	Base de datos y API conectada
Sprint 4	Interfaz web o página dinámica
Sprint 5	Pruebas integrales + documentación
7. Beneficios del modelo híbrido Scrum + Espiral

Mejor control del avance.

Reducción de riesgos en hardware y software.

Entregas rápidas y funcionales.

Permite cambios sin causar retrocesos grandes.

Ideal para proyectos educativos con varios componentes.

8. Conclusión

El modelo híbrido Scrum + Espiral permite desarrollar el proyecto de manera estructurada, segura y flexible.
Scrum aporta organización y ritmo; Espiral reduce riesgos y mejora las decisiones.
La combinación garantiza un resultado final más completo y mejor documentado.