# Janus

> **Aviso — proyecto personal**
>
> Este es un proyecto personal, entregado **«tal cual»** y **sin garantía de ningún tipo**, expresa ni implícita. Hasta donde permite la ley, **rechazo cualquier responsabilidad** por pérdidas, daños, pérdida de datos, incidentes de seguridad, caídas u otros perjuicios derivados del uso, el despliegue, la modificación o una mala configuración de este software, de sus imágenes o de esta documentación.
>
> El soporte se presta solo de forma **voluntaria y según disponibilidad**, cuando puedo y quiero hacerlo. No está garantizado y puede cesar en cualquier momento. Cada usuario es responsable de revisar la seguridad, las licencias y el cumplimiento de su propio despliegue, y de mantener sus propias copias de seguridad.

Janus es un inventario modular de activos de TI: un catálogo consultable, un árbol visual de ubicaciones (sitio → edificio → planta → sala → mesa) y un único lugar donde vive cada dispositivo, su estado y su asignación.

Este repositorio distribuye las **imágenes Docker publicadas** y la documentación necesaria para ejecutarlas. El código fuente de la aplicación se mantiene en un repositorio privado.

![Inicio de sesión de Janus](screenshots/01-login.jpeg)

## Qué hace

- **Inventario para cualquier tipo de activo** — las categorías definen los campos, así que monitores, portátiles, switches, teléfonos o impresoras comparten una sola lista sin una tabla por tipo.
- **Ubicaciones en árbol** — sitios, edificios, plantas, salas y mesas; cada lugar muestra los activos asignados directamente a él, agrupados por categoría detrás de un contador y desplegables en el sitio. Los activos se pueden mover a otra ubicación o quedar sin asignar sin borrarlos.
- **Catálogo** — categorías anidadas, un diccionario global de campos y contención por categoría.
- **Ubicación efectiva** — un activo hereda la ubicación de su contenedor, de modo que una tarjeta dentro de un rack dentro de una sala se sigue encontrando desde la sala.
- **Estados, búsqueda y filtros** — estado, ubicación, texto libre y columnas según la categoría.
- **Sesiones y permisos** — sesiones en cookie httpOnly, grupos con niveles de lectura y gestión por módulo y un superusuario para los metadatos.
- **Planos y fotos** — un plano por sitio, edificio o planta y una foto por lugar, guardados en PostgreSQL.
- **Red lógica** (módulo incluido) — VLANs, subredes y una cuadrícula de direcciones.

![Categorías del inventario](screenshots/02-inventory.jpeg)

| Activos | Formulario de activo |
| --- | --- |
| ![Inventario de activos](screenshots/03-assets.jpeg) | ![Formulario de activo](screenshots/05-asset-form.jpeg) |

| Ubicaciones con sus activos | Catálogo |
| --- | --- |
| ![Árbol de ubicaciones](screenshots/04-locations.jpeg) | ![Catálogo](screenshots/06-catalogue.jpeg) |

## Inicio rápido

Requisitos: Docker Engine o Docker Desktop con Compose v2.

```bash
cp .env.example .env
# Edita .env y define un JANUS_JWT_SECRET de al menos 32 bytes:
#   openssl rand -base64 48

docker compose up -d
```

Abre <http://localhost:8080>.

El primer arranque crea el superusuario `admin@janus.local` e imprime una contraseña temporal **una sola vez** en el log del contenedor:

```bash
docker compose logs backend | grep -A2 "superuser created"
```

Inicia sesión, cambia la contraseña y explora los datos de ejemplo de seguridad y red. El catálogo de activos empieza vacío; las capturas de arriba usan un conjunto de datos de demostración aparte. El perfil del compose por defecto arranca en modo desarrollo, siembra los usuarios y la red de ejemplo y registra el correo en el log en vez de enviarlo. No es una configuración de producción.

### Imágenes publicadas

| Imagen | Propósito |
| --- | --- |
| `ghcr.io/sanju-es/asgard-janus-public-backend:<tag>` | API de Go, migraciones embebidas y seed; no se publica en el host |
| `ghcr.io/sanju-es/asgard-janus-public-frontend:<tag>` | Cliente Vue compilado servido por nginx, que redirige `/api` al backend |

Fija `JANUS_VERSION` en `.env` a una etiqueta publicada; `latest` es cómodo para una primera prueba, pero no para producción. El compose descarga las dos imágenes y arranca PostgreSQL 16 junto a ellas.

## Configuración

| Variable | Valor por defecto en el compose de demostración | Notas |
| --- | --- | --- |
| `JANUS_HTTP_PORT` | `8080` | Puerto del host para el cliente web |
| `JANUS_PUBLIC_URL` | `http://localhost:8080` | Origen público usado en enlaces y CORS |
| `JANUS_JWT_SECRET` | — | **Obligatorio**, al menos 32 bytes, sin espacios |
| `JANUS_ENV` | `dev` | `production` activa las reglas de endurecimiento |
| `JANUS_SECURE_COOKIE` | `false` | Debe ser `true` detrás de HTTPS |
| `JANUS_SEED_EXAMPLE` | `true` | Datos de demostración; se rechaza en producción |
| `JANUS_MAIL_TRANSPORT` | `log` | `smtp` es obligatorio en producción |
| `JANUS_ADMIN_EMAIL` | `admin@janus.local` | Superusuario inicial |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `janus` / — / `janus` | Base de datos incluida; la contraseña es obligatoria |

Consulta [`.env.example`](.env.example) para ver el perfil de demostración completo.

## Lista de comprobación para producción

- Pon el cliente web detrás de **HTTPS** y define `JANUS_ENV=production` y `JANUS_SECURE_COOKIE=true`.
- Usa un `JANUS_JWT_SECRET` aleatorio (32+ bytes) y una contraseña de base de datos fuerte.
- Configura SMTP (`JANUS_MAIL_TRANSPORT=smtp`, host, puerto, usuario, contraseña y remitente); el transporte de log es solo para desarrollo.
- Desactiva los datos de demostración (`JANUS_SEED_EXAMPLE=false`) y no publiques el puerto de la base de datos.
- Fija las etiquetas de las imágenes y haz copias de seguridad de PostgreSQL del volumen `janus_pgdata`.
- El contenedor escucha en el 8080; termina TLS delante de él (proxy inverso o ingress) y reenvía `/` y `/api`.
- Mantén la cuenta de administración y la contraseña inicial fuera del repositorio; rota las credenciales tras el primer inicio de sesión.
- Revisa los hallazgos de seguridad registrados en el repositorio privado antes de exponer el servicio.

## Arquitectura

```
navegador ──► frontend (nginx :80) ──/api──► backend (Go :8080) ──► PostgreSQL 16
```

Dos contenedores de aplicación: el frontend sirve el cliente y redirige `/api` al backend, que aplica las migraciones embebidas al arrancar (`JANUS_MIGRATE=true`), crea el superusuario cuando la base está vacía y, opcionalmente, siembra el conjunto de datos de ejemplo. La base de datos es el único servicio con volumen; el backend no publica su puerto. Las fotos y los planos subidos viven en PostgreSQL, así que el volumen de la base de datos es el único volumen con estado.

## Alcance del repositorio

Este repositorio público contiene solo:

- las referencias de las imágenes publicadas y el archivo Compose;
- el workflow que construye y publica esas imágenes desde el código privado;
- el resumen de cambios de cada versión publicado en [`CHANGELOG.md`](CHANGELOG.md);
- la documentación de ejecución y las capturas de este README;
- la [LICENCIA](LICENSE) ISC.

**No** contiene el código fuente de la aplicación, credenciales ni datos de producción. Las capturas usan datos de demostración ficticios.

## Licencia

Publicado bajo la [licencia ISC](LICENSE). Las imágenes y esta documentación se distribuyen con los mismos términos; el código fuente se mantiene en un repositorio privado. Los componentes de terceros conservan sus propias licencias.
