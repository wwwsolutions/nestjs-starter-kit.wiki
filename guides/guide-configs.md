# Guide - Configs

## `api-config-app`

This is a configuration library powered by ___@nestjs/config___ and ___Joi___. It loads ___environment variables___ from `.env.*` files and uses ___validation.schema___ for validation which is also used to set default values. Finally, it exposes `ApiConfigAppModule` and different configurations which can be consumed in different ways by the application.

> This library is required and encapsulates configurations for core application functionality.

### Structure

- __`libs/api/config/app`__
  - __`src`__
    - __`lib`__
      - __`configs`__
        - ___[app.configuration.ts](xxx)___
        - ___[environment.configuration.ts](xxx)___
        - ___[winston.configuration.ts](xxx)___
      - __`constants`__
        - ___[app.constants.ts](xxx)___
        - ___[environment.constants.ts](xxx)___
        - ___[winston.constants.ts](xxx)___
      - __`registrations`__
        - ___[app-configs.registration.ts](xxx)___
      - ___[api-config-app.module.ts](xxx)___
      - ___[validation.schema.ts](xxx)___
    - ___[index.ts](xxx)___

### Usage

- __environment variables:__
  - ___add/edit environment variables in `.env.*` files.___

- __validation and defaults:__
  - ___add/edit validation rules for environment variables in `validation.schema.ts` file.___

- __application configuration registration:__
  - ___add/edit application configuration set in `app-configs.registration.ts` file.___

---

## `api-config-features`

This is a configuration library powered by ___@nestjs/config___ and ___Joi___. It loads ___environment variables___ from `.env.*` files and uses ___validation.schema___ for validation which is also used to set default values. Finally, it exposes `ApiConfigFeaturesModule` and different configurations which can be consumed in different ways by the application.

> Configurations in this library are optional.

### Structure

- __`libs/api/config/features`__
  - __`src`__
    - __`lib`__
      - __`configs`__
        - ___[graphql.configuration.ts](xxx)___
        - ___[postgresql.configuration.ts](xxx)___
        - ___[prisma.configuration.ts](xxx)___
      - __`constants`__
        - ___[prisma.constants.ts](xxx)___
      - __`registrations`__
        - ___[feature-configs.registration.ts](xxx)___
        - ___[integration-configs.registration.ts](xxx)___
      - ___[api-config-features.module.ts](xxx)___
      - ___[validation.schema.ts](xxx)___
    - ___[index.ts](xxx)___

### Usage

- __environment variables:__
  - ___add/edit environment variables in `.env.*` files.___

- __validation and defaults:__
  - ___add/edit validation rules for environment variables in `validation.schema.ts` file.___

- __API integration configuration registration:__
  - ___add/change API integration configuration set in `api-integration-configs.registration.ts` file.___

- __business logic (features) configuration registration:__
  - ___add feature configuration in `business-logic-configs.registration.ts` file.___

---

## `api-config-docker`

STATUS: unfinished

This is a custom virtualization library powered by ___Nx commands___ and ___docker-compose___. The purpose of the library is to serve as a container for docker-compose config fragments which can be combined and executed to build a final docker-compose files in different contexts. It exposes no modules and no configurations.

### Structure

- __`libs/api/config/docker`__
  - __`src`__
    - __`ci`__
    - __`development`__
      - __`seeds`__
      - ___[Dockerfile.multistage](xxx)___
      - ___[base.yaml](xxx)___
      - ___[environment.yaml](xxx)___
      - ___[networks.yaml](xxx)___
      - ___[ports.yaml](xxx)___
      - ___[volumes.yaml](xxx)___
    - __`production`__
    - __`staging`__
    - __`test`__
  - ___[project.json](xxx)___

### Workflow

#### Generate docker-compose file and execute

> It generates __`.docker/generated/docker-compose-stack.development.yaml`__ file and execute it by building images and starting containers in detached mode for corresponding context.

- __run command sequence:__
  - ___nx run api-config-docker:compose --mode=development___
  - ___nx run api-config-docker:up --mode=development___

#### Stop containers and clean up

> It stops containers and removes volumes and then cleans up by removing __`.docker/generated/docker-compose-stack.development.yaml`__ file for corresponding context.

- __run command sequence:__
  - ___nx run api-config-docker:down --mode=development___
  - ___nx run api-config-docker:clean --mode=development___

### Motivation

Why did I organized it in this manner?

- modularization - to isolate all virtualization script in one place.
- practicality - good riddance to npm script clutter
- flexibility - comes with utilization of Nx commands

---

## `api-config-codegen`

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### Structure

---
