# Domains | Business logic

> Example from Rest-Mongoose integration

## Article Domain

> Each library has a single responsibility.

### Install Dependencies

```npm
npm install xxxxxxxxxxxxxx

npm i -D xxxxxxxxxxxxxxxxxxx
```

### Structure

- __`libs/api/domain/article`__ **DOMAIN**
  - __`data-access`__ **DATA LAYER**
    - __`src`__
      - __`lib`__
        - __`models`__
          - ___[xxx.model.ts](xxx)___
        - ___[api-domain-article-data-access.module.ts](xxx)___
        - ___[article.service.ts](xxx)___
      - ___[index.ts](xxx)___

  - __`feature`__ **API LAYER**
    - __`src`__
      - __`lib`__
        - __`decorators`__
          - ___[ctx-user.decorator.ts](xxx)___
        - __`guards`__
          - ___[gql-auth.guard.ts](xxx)___
        - __`resolvers`__
          - ___[auth.resolver.ts](xxx)___
        - __`strategies`__
          - ___[xxx.strategy.ts](xxx)___
          - ___[local.strategy.ts](xxx)___
        - ___[api-domain-article-feature.module.ts](xxx)___
      - ___[index.ts](xxx)___

## `api-domain-article-feature`

This is base domain library which holds:

- ___xxxxxxxx___
- ___xxxxxxxx___
- ___xxxxxxxx___

##### _GENERATE_

```bash
nx generate @nrwl/nest:library --name=feature --directory=api/domain/article --buildable --standaloneConfig --strict --tags=type:feature,scope:api --no-interactive
```

##### _EDIT FILES_

```ts
// libs/api/domain/article/feature/src/lib/api-domain-article-feature.module.ts
```

```ts
// libs/api/domain/article/feature/src/lib/guards/gql-auth.guard.ts
```

```ts
// libs/api/domain/article/feature/src/lib/resolvers/auth.resolver.ts
```

```ts
// libs/api/domain/article/feature/src/lib/strategies/xxx.strategy.ts
```

```ts
// libs/api/domain/article/feature/src/lib/strategies/local.strategy.ts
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
