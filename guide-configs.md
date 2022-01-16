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
  - ___[project.json](xxx)___
  - ___[package.json](xxx)___

### Usage

- __environment variables:__
  - ___add environment variables in `.env.*` files.___

- __validation and defaults:__
  - ___add/edit validation rules for environment variables in `validation.schema.ts` file.___

- __application configuration registration:__
  - ___add/edit application configuration set in `app-configs.registration.ts` file.___

---

## `api-config-features`

This is a configuration library powered by ___@nestjs/config___ and ___Joi___. It loads ___environment variables___ from `.env.*` files and uses ___validation.schema___ for validation which is also used to set default values. Finally, it exposes `ApiConfigFeaturesModule` and different configurations which can be consumed in different ways by the application.

> This library is optional.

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
  - ___[project.json](xxx)___
  - ___[package.json](xxx)___

### Usage

- __environment variables:__
  - ___add environment variables in `.env.*` files.___

- __validation and defaults:__
  - ___add/edit validation rules for environment variables in `validation.schema.ts` file.___

- __API integration configuration registration:__
  - ___add/change API integration configuration set in `api-integration-configs.registration.ts` file.___

- __business logic (features) configuration registration:__
  - ___add feature configuration in `business-logic-configs.registration.ts` file.___

---

## `api-config-docker`

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### Structure

---

## `api-config-codegen`

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### Structure

---
