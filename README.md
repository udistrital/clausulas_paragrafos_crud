# clausulas_paragrafos_crud

API CRUD desarrollada en NestJS para la gestión de base de datos no relacional (MongoDB).

# Especificaciones Técnicas

## Tecnologías Implementadas y Versiones

- [Node.js](https://nodejs.org/): 24.21.0
- [NestJS](https://github.com/nestjs/nest): 12.3.2
- [Nest CLI](https://docs.nestjs.com/cli/overview): 12.0.11
- [MongoDB](https://github.com/mongodb/mongo): versión mínima soportada 4.0
- [Mongoose](https://mongoosejs.com/): 8.15.2 (driver `mongodb` 6.16)
- [pnpm](https://pnpm.io/): 12.9.1

**NOTA:** `mongoose` está fijado en `~8.15.2` porque la base de los ambientes es MongoDB 4.0 (wire version 7). El driver `mongodb` 6.17 y posteriores (Mongoose 8.16 o superior) exige MongoDB 4.2, y el driver 7.x (Mongoose 9) exige 4.4. No suba `mongoose` de versión menor hasta que la base se actualice.

## Instalación

```shell
#1. Clonar el repositorio
git clone  https://github.com/udistrital/clausulas_paragrafos_crud.git #Opcion 1: Via HTTPS
git clone  git@github.com:udistrital/clausulas_paragrafos_crud.git #Opcion 2: Via SSH

#2. Moverse a la carpeta del repositorio
cd clausulas_paragrafos_crud

#3. Moverse a la rama **develop**
git pull origin develop && git checkout develop

#4. Instalar pnpm y las dependencias
npm install -g pnpm
pnpm install --frozen-lockfile
```

## Variables de Entorno

```shell
CLAUSUAS_PARAGRAFOS_DB_USER=[usuario con acceso a la base de datos]
CLAUSUAS_PARAGRAFOS_DB_PASS=[password del usuario]
CLAUSUAS_PARAGRAFOS_DB_HOST=[Host de la base de datos]
CLAUSUAS_PARAGRAFOS_DB_PORT=[Puerto de conexión con la base de datos]
CLAUSUAS_PARAGRAFOS_DB_NAME=[nombre de la base de datos]
CLAUSUAS_PARAGRAFOS_DB_AUTH=[nombre de la base de datos de credenciales]
PORT=[puerto en el que expone el servicio, 8080 por defecto]
```

**NOTA:** Las variables se asignan en un archivo privado .env

## Ejecución del Proyecto

```shell
# 1. Crear el archivo .env y asignar las variables de entorno
touch .env

# 2. Levantar el servicio
pnpm run start:dev
```

## Ejecución Pruebas

Pruebas unitarias
```shell
# Test
pnpm test

# Se ejecutará jest, validando los casos de prueba en los archivos .spec.ts

# Test con reporte de cobertura (carpeta coverage/)
pnpm run test:cov
```

Pruebas e2e
```shell
# Valida el endpoint de salud (no requiere MongoDB ni .env)
pnpm run test:e2e
```

Pruebas de integración
```shell
# Requiere una MongoDB accesible y el .env configurado.
# Usan la base clausulas_integration (o INTEGRATION_DB_NAME) y la eliminan al terminar.
pnpm run test:integration
```

Análisis estático y formato
```shell
# Lint (corrige automáticamente lo que pueda, --fix)
pnpm run lint

# Formato con Prettier
pnpm run format
```

**NOTA:** Use siempre `pnpm test` y no `jest` directamente: los scripts ejecutan Jest con `--experimental-vm-modules`.

# Estado CI

| Develop | Release 0.0.1 | Master |
| -- | -- | -- |
| [![Build Status](https://hubci.portaloas.udistrital.edu.co/api/badges/udistrital/clausulas_paragrafos_crud/status.svg?ref=refs/heads/develop)](https://hubci.portaloas.udistrital.edu.co/udistrital/clausulas_paragrafos_crud) | [![Build Status](https://hubci.portaloas.udistrital.edu.co/api/badges/udistrital/clausulas_paragrafos_crud/status.svg?ref=refs/heads/release/0.0.1)](https://hubci.portaloas.udistrital.edu.co/udistrital/clausulas_paragrafos_crud) | [![Build Status](https://hubci.portaloas.udistrital.edu.co/api/badges/udistrital/clausulas_paragrafos_crud/status.svg)](https://hubci.portaloas.udistrital.edu.co/udistrital/clausulas_paragrafos_crud) |

# Modelo de Datos

![Modelo de datos Formularios dinámicos](/database/Modelo-datos-Clausulas-Paragrafos.png)

[Archivo de modelo de datos](/database/modelo-datos-no-relacional-clausulas-paragrafos.drawio)

# Licencia

clausulas_paragrafos_crud is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

clausulas_paragrafos_crud is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with novedades_crud. If not, see https://www.gnu.org/licenses/.
