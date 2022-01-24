# Integrations

> Example from Rest-Mongoose integration

## Openapi Generator

> Auto-generate angular types

### Install Dependencies

```npm
npm i -D @openapitools/openapi-generator-cli
npm i -D @nrwl/angular
```

### Structure

- __`libs/shared/api`__ **DOMAIN**
  - __`src`__
    - __`lib`__
      - (auto-generated content by openapi-generator)
    - ___[index.ts](xxx)___

### Add config files @root

```json
// openapitools.json
{
  "$schema": "./node_modules/@openapitools/openapi-generator-cli/config.schema.json",
  "spaces": 2,
  "generator-cli": {
    "version": "5.2.0"
  }
}
```

```json
// openapiconfig.json
{
  "serviceSuffix": "ApiService",
  "ngVersion": "12.0.0"
}
```

##### GENERATE LIBRARY

> Generate shared Angular library to hold auto-generated types

```bash
nx generate @nrwl/angular:library --name=api --directory=shared --buildable --standaloneConfig --strict --tags=type:data-access,scope:shared --no-interactive
```

##### DELETE MODULE FILE

```ts
// libs/shared/api/src/lib/shared-api.module.ts
```

##### EDIT BARREL FILE

```ts
// libs/shared/api/src/index.ts
export * from './lib';
```

##### GENERATE DEMO APPLICATION

> Generate demo angular app

```bash
nx generate @nrwl/angular:application --name=client-angular --style=css --backendProject=api --e2eTestRunner=none --prefix=demo --skipTests --standaloneConfig --tags=scope:app --no-interactive --dry-run
```

##### EDIT `proxy.conf.json`

```ts
{
  "/api": {
    "target": "http://localhost:3000/api",
    "secure": false
  }
}
```

##### EDIT `.eslintignore`

```yaml
node_modules

**/generated

libs/api/data-access/prisma/src/lib

libs/api/data-access/models/src/lib

libs/shared/data-access-api/src/lib
```

##### _EXPOSE PUBLIC API_

```ts
// libs/api/domain/article/feature/src/index.ts
```

## `api-domain-article-data-access`

Contains domain's __data layer__ and exposes:

- ___xxxxxxxxxxxxx___
- ___xxxxxxxxxxxxx___
- ___xxxxxxxxxxxxx___

##### _GENERATE_

```bash
nx generate @nrwl/nest:library --name=data-access --directory=api/domain/article --buildable --standaloneConfig --strict --tags=type:data-access,scope:api --no-interactive
```

##### _EDIT FILES_

```ts
// libs/api/domain/article/data-access/src/lib/api-domain-article-data-access.module.ts
```

##### _CREATE FILES_

```ts
// libs/api/domain/article/data-access/src/lib/article.service.ts

```

```ts
// libs/api/domain/article/data-access/src/lib/models/xxx.model.ts
```

##### _EXPOSE PUBLIC API_

```ts
// libs/api/domain/article/data-access/src/index.ts
```

---

### Register domain

 > Add feature module name to the ***domains*** array.

```typescript
// libs/api/core/src/lib/registrations/domains.registration.ts 

import { ApiDomainArticleFeatureModule } from '@wwwsolutions/api/domain/article/feature';

export const domains: NestImportsType = [ApiDomainArticleFeatureModule];
```

### Implement PROTECTED|RESTRICTED API

Utilize guards.

```typescript
// libs/api/domain/users/feature/src/lib/users.resolver.ts
```
