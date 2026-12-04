# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y este proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

## [1.2.0] - 2026-12-04

### Added
- Pipeline completo de integración continua en GitHub Actions (`.github/workflows/ci.yml`): validación de Docker Compose, construcción de imágenes `php` y `nginx`, verificación de sintaxis con `php -l`, levantamiento con `docker-compose.ci.yml`, pruebas Nginx→PHP, PHP→MySQL, prueba de `/api.php?action=list` y limpieza automática (`8744969`).
- Evidencia de ejecución exitosa de Jenkins (log de consola de build #14) en `docs/evidencias/build-14-console.log` (`a67cb9e`).
- Archivo `CHANGELOG.md` con el historial de cambios y versionado semántico de las tres entregas.

### Security
- Saneamiento de la plantilla `jenkins/.env.example` reemplazando valores por defecto por marcadores genéricos (`b7a12b5`).

## [1.1.0] - 2026-11-23

### Added
- Pipeline declarativo en `Jenkinsfile` con etapas `Checkout`, `Build`, `Test` y bloque `post` (`3677739`).
- Imagen personalizada de Nginx (`Dockerfile.nginx`) y configuración de CI aislada (`docker-compose.ci.yml`) sin volúmenes, puertos ni nombres fijos (`3677739`).
- Infraestructura de Jenkins as Code en `jenkins/` (`Dockerfile`, `docker-compose.yml`, `jenkins.yaml`, `plugins.txt`, `.env.example`) (`3018060`, `5b29e7e`, `b645815`).

### Changed
- Actualización del título de la aplicación en `app/index.php` y su validación en `Jenkinsfile` (`916e1e4`, `fda4e3e`, `7dc67a8`).
- Detección automática del GID del socket Docker en `jenkins/docker-entrypoint.sh` (`ff80ee3`).

### Fixed
- Soporte IPv6 en `app/nginx/nginx.conf` y uso de `127.0.0.1` en `wget` para healthchecks y pruebas de `Jenkinsfile` (`e43888c`, `e410305`).
- Eliminación de comandos `docker exec`/`docker logs` en `Jenkinsfile` por incompatibilidad con `docker-socket-proxy` HAProxy (`a5fc629`).

## [1.0.0] - 2026-11-08

### Added
- Aplicación web CRUD de gestión de tareas *TaskFlow* en PHP puro, HTML, CSS y JavaScript (`app/index.php`, `app/api.php`, `app/frontend/`) (`f3af435`).
- Contenerización y orquestación con Docker Compose para PHP-FPM, Nginx y MySQL (`Dockerfile`, `docker-compose.yml`, `app/nginx/nginx.conf`, `.env.example`, `.dockerignore`) (`d9818f6`, `c3389c4`).
- Healthcheck en el servicio `db` para esperar la disponibilidad de MySQL antes de iniciar los servicios dependientes (`9679174`).
- Documentación de despliegue y comunicación entre contenedores en `README.md` (`c14f902`).
- Configuración inicial del pipeline de CI en GitHub Actions (`.github/workflows/ci.yml`) y su documentación en `README.md` (`a3d1fc5`, `04fcad8`).

[1.2.0]: https://github.com/DanjVega001/app_integracion_continua/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/DanjVega001/app_integracion_continua/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/DanjVega001/app_integracion_continua/releases/tag/v1.0.0
