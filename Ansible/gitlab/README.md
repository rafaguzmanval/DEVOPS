# Despliegue de GitLab CE con Ansible

Playbook de Ansible para desplegar y configurar GitLab Community Edition mediante Docker, con roles modulares para instalación, configuración post-instalación, registro de runners y backups.

## Requisitos

- **8 GB RAM mínimo** en el nodo destino (GitLab requiere al menos 4 GB; se recomiendan 8 GB para un funcionamiento estable).
- **Docker** — El rol `setup` instala Docker automáticamente si no está presente. Soporta familias Debian/Ubuntu y RHEL.
- **Python 3** — Se instala automáticamente vía el rol `setup`.
- **Colecciones de Ansible** (definidas en `requirements.yml`):

  | Colección | Versión |
  |---|---|
  | `community.docker` | >= 3.4.0 |
  | `community.general` | >= 7.0.0 |

  Instalarlas con:
  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```

- **Acceso root** vía `become: true` (contraseña o clave SSH configurada).

## Uso

El playbook sigue el patrón **dispatcher** del repositorio: se invoca siempre `gitlab.yml` y se selecciona el rol mediante la variable `role_to_execute`.

```bash
# Setup — Desplegar GitLab CE
ansible-playbook gitlab.yml -e "host=<group> role_to_execute=setup"

# Configure — Configuración vía API REST (usuarios, grupos, proyectos, ajustes)
ansible-playbook gitlab.yml -e "host=<group> role_to_execute=configure" -e "gitlab_admin_token=<token>"

# Setup Runner — Registrar y desplegar un runner compartido
ansible-playbook gitlab.yml -e "host=<group> role_to_execute=setup_runner" -e "gitlab_admin_token=<token>"

# Backup — Backup de aplicación y configuración
ansible-playbook gitlab.yml -e "host=<group> role_to_execute=backup"
```

Donde `<group>` es el grupo de inventario de Ansible (por ejemplo `gitlab` o `all`).

También se puede desplegar localmente mediante Vagrant:

```bash
cd Ansible/gitlab
vagrant up
```

El `Vagrantfile` provisiona automáticamente una VM Ubuntu 24.04 con 8 GB de RAM y ejecuta el rol `setup`.

### Contraseña inicial de root

Al finalizar el rol `setup`, GitLab genera una contraseña temporal para el usuario `root` que se almacena dentro del contenedor en `/etc/gitlab/initial_root_password`. El playbook:

1. Lee la contraseña automáticamente.
2. La muestra por pantalla.
3. La guarda en `./gitlab_root_password.txt` (local, permisos `0600`).

Si se pierde, se puede recuperar ejecutando en el servidor:

```bash
docker exec gitlab cat /etc/gitlab/initial_root_password
```

## Roles

### `setup`

Despliegue completo de GitLab CE desde cero. Incluye:

| Sub-tarea | Descripción |
|---|---|
| `install_docker` | Instala Docker Engine y Docker Compose si no están presentes (Debian/Ubuntu o RHEL). |
| `install_python` | Asegura que Python 3 está instalado (requisito para el módulo `docker_container`). |
| `prepare_configs` | Crea los directorios de configuración, logs y datos; genera el `docker-compose.yml` a partir de plantilla. |
| `deploy_compose` | Levanta el stack con `docker compose`, espera el health check HTTP (`/-/health`) y captura la contraseña inicial de root. |

Configura GitLab en modo `network_mode: host` para rendimiento óptimo. Usa `shm_size: 256m` para evitar problemas de memoria compartida.

### `configure`

Configuración post-instalación vía API REST de GitLab. Requiere `gitlab_admin_token`.

| Sub-tarea | Descripción |
|---|---|
| `create_users` | Crea usuarios a partir de `gitlab_users_list`. Omite duplicados (idempotente). |
| `create_groups` | Crea grupos a partir de `gitlab_groups_list`. Omite duplicados. |
| `create_projects` | Crea proyectos a partir de `gitlab_projects_list`. Omite duplicados. |
| `configure_settings` | Aplica ajustes globales de GitLab vía `gitlab_settings`. |

### `setup_runner`

Registra un runner compartido de instancia y lo despliega como contenedor Docker. Usa un token temporal generado por API que se destruye automáticamente al finalizar (bloque `always`).

| Sub-tarea | Descripción |
|---|---|
| `create_runner_token` | Crea un token de runner vía API REST (`POST /user/runners`). |
| `deploy_runner_container` | Despliega el contenedor `gitlab/gitlab-runner` montando `/var/run/docker.sock`. |
| `register_runner` | Ejecuta `gitlab-runner register` dentro del contenedor con el token generado. |
| `destroy_runner_token` | Revoca el token de runner (`DELETE /runners/{id}`) en el bloque `always`. |

### `backup`

Realiza backup de la aplicación GitLab y de los archivos de configuración.

| Sub-tarea | Descripción |
|---|---|
| `create_backup_dirs` | Crea los directorios de destino para backups. |
| `backup_application` | Ejecuta `gitlab-backup create` dentro del contenedor. |
| `backup_config` | Copia `gitlab.rb` y `gitlab-secrets.json` al directorio de backup de configuración. |
| `report_backup` | Muestra un resumen con las rutas de los backups generados. |

## Variables

### Rol `setup`

| Variable | Default | Descripción |
|---|---|---|
| `gitlab_compose_dir` | `/opt/gitlab` | Directorio del proyecto Docker Compose. |
| `gitlab_docker_image` | `gitlab/gitlab-ce:latest` | Imagen Docker de GitLab. |
| `gitlab_container_name` | `gitlab` | Nombre del contenedor. |
| `gitlab_hostname` | `0.0.0.0` | Hostname de bind. |
| `gitlab_http_port` | `80` | Puerto HTTP. |
| `gitlab_https_port` | `443` | Puerto HTTPS. |
| `gitlab_ssh_port` | `22` | Puerto SSH. |
| `gitlab_config_dir` | `/opt/gitlab/config` | Directorio de configuración montado en `/etc/gitlab`. |
| `gitlab_logs_dir` | `/opt/gitlab/logs` | Directorio de logs montado en `/var/log/gitlab`. |
| `gitlab_data_dir` | `/opt/gitlab/data` | Directorio de datos montado en `/var/opt/gitlab`. |
| `gitlab_external_url` | `http://<ansible_default_ipv4>` | URL externa de GitLab (omnibus config). |
| `gitlab_omnibus_config` | `""` | Configuración adicional de Omnibus (se inyecta en `GITLAB_OMNIBUS_CONFIG`). |

### Rol `configure`

| Variable | Default | Descripción |
|---|---|---|
| `gitlab_api_url` | `http://localhost/api/v4` | URL base de la API REST de GitLab. |
| `gitlab_admin_token` | `""` | Token de administrador para autenticación API. **Requerido.** |
| `gitlab_users_list` | `[]` | Lista de usuarios a crear. Cada elemento es un objeto con `username`, `email`, `name`, `password`, etc. |
| `gitlab_groups_list` | `[]` | Lista de grupos a crear. Cada elemento es un objeto con `name`, `path`, etc. |
| `gitlab_projects_list` | `[]` | Lista de proyectos a crear. Cada elemento es un objeto con `name`, `path`, `namespace_id`, etc. |
| `gitlab_settings` | `{}` | Objeto con ajustes globales de aplicación (ver [documentación de GitLab](https://docs.gitlab.com/api/settings/)). |

### Rol `setup_runner`

| Variable | Default | Descripción |
|---|---|---|
| `gitlab_admin_token` | `""` | Token de administrador. **Requerido.** |
| `gitlab_runner_image` | `gitlab/gitlab-runner:latest` | Imagen del runner. |
| `gitlab_runner_container_name` | `gitlab-runner` | Nombre del contenedor runner. |
| `gitlab_runner_config_dir` | `/opt/gitlab-runner/config` | Directorio de configuración del runner. |
| `gitlab_runner_default_image` | `alpine:latest` | Imagen por defecto para ejecutar jobs. |
| `gitlab_runner_executor` | `docker` | Ejecutor del runner. |
| `gitlab_runner_description` | `shared-docker-runner` | Descripción del runner. |

### Rol `backup`

| Variable | Default | Descripción |
|---|---|---|
| `gitlab_container_name` | `gitlab` | Nombre del contenedor GitLab. |
| `gitlab_backup_dir` | `/opt/gitlab/backups` | Directorio donde se almacena el backup de aplicación. |
| `gitlab_config_backup_dir` | `/opt/gitlab/config-backup` | Directorio donde se almacena el backup de configuración. |
| `gitlab_config_dir` | `/etc/gitlab` | Ruta dentro del contenedor a los archivos de configuración. |

## Seguridad

- **No hay contraseñas hardcodeadas** en los archivos `defaults/main.yml`. Todas las credenciales se pasan en tiempo de ejecución vía `-e`, `group_vars` o `ansible-vault`.
- **Token de runner efímero**: El rol `setup_runner` genera un token vía API, lo usa para registrar el runner y lo revoca automáticamente en el bloque `always` (tarea `destroy_runner_token`). El token nunca queda persistido en el sistema de archivos del nodo Ansible ni del servidor GitLab.
- **Contraseña inicial de root**: Se captura automáticamente y se guarda en `./gitlab_root_password.txt` con permisos `0600` en el nodo de control. Se debe cambiar inmediatamente tras el primer inicio de sesión.
- **Rotación de tokens**: Se recomienda rotar el `gitlab_admin_token` periódicamente. El playbook no gestiona la rotación automáticamente; debe hacerse manualmente desde la interfaz de administración de GitLab (Settings → Access Tokens).
- **Cifrado en reposo**: Los volúmenes Docker de GitLab (`/opt/gitlab/config`, `/opt/gitlab/logs`, `/opt/gitlab/data`) no están cifrados por defecto. Para entornos productivos, considere usar cifrado a nivel de disco (LUKS, dm-crypt).

## Consideraciones de Alta Disponibilidad

- **Single-node**: Este playbook despliega GitLab CE en un solo nodo con `network_mode: host`. No hay balanceador de carga, replicación de base de datos ni failover automático.
- **Escalado horizontal**: GitLab CE no soporta clustering nativo. Para HA se requiere GitLab Premium/Ultimate con configuración multi-nodo (consul, PgSQL en streaming replication, Redis Sentinel, múltiples servidores de aplicación).
- **Backup**: El rol `backup` no transfiere los backups a un destino externo. Se recomienda complementar con herramientas como `rsync`, `rclone` o un pipeline de CI/CD que copie los backups a almacenamiento externo (S3, NFS, etc.).
- **Futuro**: La HA multi-nodo queda fuera del alcance de este playbook y se documentará como una mejora futura.

## Troubleshooting

### GitLab no arranca (health check falla)

- Verificar que el servidor cumple con **8 GB de RAM**. GitLab puede fallar silenciosamente con menos memoria.
- Revisar los logs del contenedor:
  ```bash
  docker logs gitlab
  ```
- Asegurar que los puertos 80, 443 y 22 están libres en el host (GitLab usa `network_mode: host`).

### Error "Cannot connect to the Docker daemon"

- Docker no está instalado o el servicio no está corriendo. El rol `setup` lo instala automáticamente, pero si falló:
  ```bash
  systemctl status docker
  systemctl start docker
  ```
- El usuario Ansible puede no tener permisos para el socket de Docker. Verificar que pertenece al grupo `docker`:
  ```bash
  groups $USER
  ```

### Health check timeout

GitLab puede tardar varios minutos en iniciar (especialmente en la primera ejecución, donde configura la base de datos). El playbook espera hasta 5 minutos (30 reintentos × 10s). Si excede el timeout:

```bash
docker logs gitlab --tail 50
```

Si se ve `"RubyGems system path updated"` o `"Database migrated"`, GitLab sigue iniciando — es normal que tarde.

### Token de administrador no válido

- Verificar que el token se pasa correctamente:
  ```bash
  ansible-playbook gitlab.yml -e "role_to_execute=configure" -e "gitlab_admin_token=glpat-..."
  ```
- El token debe tener permisos de administrador. Generarlo en GitLab: Settings → Access Tokens → Add new token (marcar `api`).
- Si el token expiró, generar uno nuevo.

### Vagrant: "No usable default provider"

- Instalar el plugin de libvirt para Vagrant:
  ```bash
  vagrant plugin install vagrant-libvirt
  ```
- Asegurar que libvirt está instalado y el usuario pertenece al grupo `libvirt`.

### Runner no aparece en GitLab

- Verificar logs del runner:
  ```bash
  docker logs gitlab-runner
  ```
- Confirmar que el token se registró correctamente. Si el paso `destroy_runner_token` falló, el runner puede quedar registrado pero sin token válido. Ejecutar de nuevo el playbook con `setup_runner`.
