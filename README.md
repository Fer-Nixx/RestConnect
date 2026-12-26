# RestConnect

**Sistema web y móvil de gestión para pymes gastronómicas.** Proyecto de título de Ingeniería en Informática (INACAP, 2023–2025), en operación en un local piloto de La Serena desde noviembre de 2025.

> El código de este proyecto es privado. Este repositorio presenta el sistema, su arquitectura y mi rol. Puedo mostrar el código en una entrevista técnica.

## Qué resuelve

RestConnect conecta a los garzones, la cocina y la administración de un restaurante en un solo sistema: los garzones toman pedidos desde una app Android y la administración controla la operación desde un panel web.

Módulos: pedidos, mesas y reservas, inventario, reportes, dashboard administrativo, usuarios y roles, e impresión de comandas.

## Arquitectura

```mermaid
flowchart LR
    A["App Android (Java)<br/>garzones"] -- "HTTPS + JWT" --> C
    B["Panel web<br/>administración"] -- "HTTPS + CSRF" --> C
    C["API REST<br/>Django REST Framework"] --> D[("MySQL")]
    C -. "hosting" .- E["PythonAnywhere<br/>SSL/TLS, respaldos diarios"]
```

Arquitectura de 3 capas: presentación (app Android y panel web), lógica de negocio (API en Django REST Framework) y datos (MySQL con integridad referencial).

## Stack

| Capa | Tecnologías |
| --- | --- |
| Backend | Python, Django, Django REST Framework |
| Base de datos | MySQL |
| Web | HTML, CSS, JavaScript, Bootstrap 5, Chart.js, DataTables |
| Móvil | Android (Java) |
| Seguridad | JWT (móvil), CSRF (web), permisos por rol, ORM contra inyección SQL, OWASP Top 10 |
| Infraestructura | PythonAnywhere, SSL/TLS, respaldos automáticos diarios |
| Herramientas | Git/GitHub, Jira, Postman, Logcat, Figma, Swagger/ReDoc |

## Resultados en el piloto

| Indicador | Resultado |
| --- | --- |
| Tiempo de respuesta de la API | 209–671 ms (Postman) y 501–890 ms (móvil), bajo el límite de 3 s |
| Incidencias críticas | 1 (desincronización de pedidos), resuelta en menos de 24 h |
| Adopción | Uso diario de todo el personal desde el primer día |
| Capacitación | 2 horas por usuario |

## Mi rol

Equipo de 3 personas. Fui **Scrum Master y desarrollador backend**:

- Diseñé e implementé la API REST y el modelo de datos en MySQL.
- Implementé la autenticación JWT y CSRF y los permisos por rol.
- Depuré la integración entre la API y la app Android con Postman y Logcat.
- Escribí pruebas unitarias y de integración del backend.
- Lideré los sprints de 3 semanas en Jira y reorganicé el equipo ante un cambio de Product Owner, cumpliendo la fecha del piloto.

## Capturas

<!-- Agrega aquí capturas de la app Android y del panel web, sin datos reales de clientes. -->

---

Hecho por **Fernando Contreras** · [LinkedIn](https://www.linkedin.com/in/fernandocontrerasrojas) · [GitHub](https://github.com/Fer-Nixx)
