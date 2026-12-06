# Cómo NO usar la IA

Museo de anti-patrones. Acá está el sistema completo de una app de cartas
coleccionables —microservicios, frontend, app móvil, infraestructura y el «kit» de
agentes que la construyó—, publicado **tal como quedó**, para que otros puedan
aprender de lo que salió mal.

## Qué vas a encontrar

| Repo | Qué es |
|---|---|
| `Vitriol-TCG-Umbrella` | Documentación de diseño, agentes y kit agencial. Empezá acá |
| `Vitriol-TCG-MS-*` | Los microservicios: auth, bff, catalog, ingest, library, ocr, rules, search, social, vector |
| `Vitriol-TCG-Frontend-Web`, `Vitriol-TCG-Mobile` | Las dos apps |
| `Vitriol-TCG-Pkg-*` | Paquetes compartidos entre servicios |
| `Vitriol-TCG-Infra`, `Vitriol-TCG-CI-Templates` | Infraestructura y plantillas de CI |

## Qué salió mal

Esto es lo que el archivo documenta, verificado sobre los repos antes de publicarlos:

- **Secretos en el historial.** Contraseñas de base de datos en más de 150 archivos,
  una app password de Gmail y parte de un token de API commiteados.
- **Entornos virtuales en el historial.** Dos repos llegaron a commitear `.venv`:
  cientos de megabytes de basura en el historial.
- **Identidad de git rota.** 491 commits firmados con nombre y email `=`, y 67 con un
  email laboral.
- **Archivos sensibles sin reglas de ignore.** Configuración con credenciales, claves
  TLS y un perfil de navegador completo al lado de los repos, sin `.gitignore`.
- **Documentación interna mezclada con el proyecto.** Mapas de red, runbooks con IPs y
  datos de terceros dentro del mismo árbol que el código.
- **Demasiados agentes sin control.** Ramas que nunca se pushearon, commits hechos por
  agentes con identidades inventadas y un «kit» de hooks que se replicó con secretos
  dentro de cada repo.

## Antes de usar nada

- No hay soporte ni mantenimiento.
- Licencia AGPL-3.0 para el código propio. Las marcas y los materiales de terceros
  pertenecen a sus dueños.
- Las credenciales, los hosts y los datos personales fueron reemplazados por
  placeholders: nada de esto corre tal cual.
