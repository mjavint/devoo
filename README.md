# devoo-template

Template para proyectos Odoo con Docker multi-stage y debugpy, gestionado con [goplt](https://github.com/your-org/goplt).

## Uso

```bash
goplt generate --template github.com/mjavint/devoo --output ./mi-odoo
```

## Variables

| Variable              | Descripción                      | Requerida | Default            |
| --------------------- | -------------------------------- | --------- | ------------------ |
| `PROJECT_NAME`        | Nombre del proyecto              | ✅        |                    |
| `ODOO_VERSION`        | Versión de Odoo                  |           | `18.0`             |
| `PYTHON_VERSION`      | Versión de Python                |           | `3.12` (3.10/3.12) |
| `WKHTMLTOPDF_VERSION` | Versión de wkhtmltopdf           |           | `0.12.6.1-3`       |
| `PG_MAJOR`            | Versión mayor de PostgreSQL      |           | `16`               |
| `POSTGRES_USER`       | Usuario de PostgreSQL            |           | `odoo`             |
| `POSTGRES_PASSWORD`   | Contraseña de PostgreSQL         | ✅        |                    |
| `POSTGRES_DB`         | Base de datos por defecto        |           | `postgres`         |
| `ODOO_PORT`           | Puerto HTTP en el host           |           | `8069`             |
| `UID`                 | UID del usuario en el contenedor |           | `1000`             |
| `GID`                 | GID del usuario en el contenedor |           | `1000`             |

## Estructura generada

```
mi-proyecto/
├── .env                        ← variables de entorno (gitignore esto)
├── Dockerfile                  ← multi-stage: base / odoo-deps / project-deps / runtime
├── docker-compose.yml
├── .docker/
│   └── project/
│       ├── apt-packages.txt    ← paquetes APT del proyecto
│       └── requirements.txt    ← deps Python del proyecto
└── addons/                     ← tus módulos Odoo
```

## Arquitectura del Dockerfile

| Stage          | Contenido                                      | Se invalida cuando…        |
| -------------- | ---------------------------------------------- | -------------------------- |
| `base`         | Python slim + system deps + wkhtmltopdf + node | Cambia PYTHON_VERSION o SO |
| `odoo-deps`    | requirements.txt oficial de Odoo               | Cambia ODOO_VERSION        |
| `project-deps` | apt-packages.txt + requirements.txt propios    | Cambian deps del proyecto  |
| `runtime`      | Imagen final, usuario odoo, debugpy listo      | —                          |
