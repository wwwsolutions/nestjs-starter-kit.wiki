# Domain/Business-logic Example

> from Prisma-GraphQL integration

## Users

> Each library has a single responsibility

### Structure

- __`libs/api/domain/users`__ **DOMAIN**
  - __`data-access`__ **DATA LAYER**
    - __`src`__
      - __`lib`__
        - __`models`__
          - ___[user-login.input.ts](xxx)___
          - ___[user-token.ts](xxx)___
          - ___[user-register.input.ts](xxx)___
        - ___[api-domain-users-data-access.module.ts](xxx)___
        - ___[users.service.ts](xxx)___
      - ___[index.ts](xxx)___

  - __`feature`__ **API LAYER**
    - __`src`__
      - __`lib`__
        - ___[api-domain-users-feature.module.ts](xxx)___
        - ___[users.resolver.ts](xxx)___
      - ___[index.ts](xxx)___

### `api-domain-users-feature`

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.

### `api-domain-users-data-access`

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book.

## Create domain

### Generate

```bash
// generate feature lib
nx generate @nrwl/nest:library --name=feature --directory=api/domain/users --buildable --standaloneConfig --strict --tags=type:feature,scope:api --no-interactive

// generate data-access lib
nx generate @nrwl/nest:library --name=data-access --directory=api/domain/users --buildable --standaloneConfig --strict --tags=type:data-access,scope:api --no-interactive
```

### Register

 > Add feature module name to the ***domains*** array.

```typescript
// libs/api/core/src/lib/registrations/domains.registration.ts 

import { ApiDomainUsersFeatureModule } from '@wwwsolutions/api/domain/users/feature';

export const domains: NestImportsType = [ApiDomainUsersFeatureModule];
```
