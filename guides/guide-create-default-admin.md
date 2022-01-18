# Feature | Business logic

> Example from Prisma-GraphQL integration

## Create default admin functionality

> Common pattern. Upon initialization application loads default admin from environment and saves it into database.

### Create admin configuration

##### __ADD ENV VARIABLES__

```yaml
# apps/api/.env.development

##### ADMIN CONFIGURATION ################################################################################

### OPTIONAL
# OVERRIDE DEFAULT VALUES FROM `libs/api/config/features/src/lib/validation.schema.ts`

# ADMIN_EMAIL='admin@example.com'
# ADMIN_PASSWORD='password'
```

##### __ADD VALIDATION__

```yaml
# libs/api/config/features/src/lib/validation.schema.ts

  /* --------------------------------------------------------------
  ADMIN
  api/config/features/src/lib/configs/admin.configuration.ts
  --------------------------------------------------------------- */

  // REQUIRED
  ADMIN_EMAIL: Joi.string()
    .email()
    .default('admin@example.com')
    .description('API default admin email'),
  ADMIN_PASSWORD: Joi.string()
    .default('password')
    .description('API default admin password'),
```

##### __CREATE CONFIGURATION FILE__

```ts
// libs/api/config/features/src/lib/configs/admin.configuration.ts

import { Inject } from '@nestjs/common';
import { ConfigType, registerAs } from '@nestjs/config';

import { AuthenticationUtils } from '@wwwsolutions/shared/utils';

import { UserCreateInput } from '@wwwsolutions/api/data-access/models';

export const adminConfiguration = registerAs('admin', async () => ({
  admin: {
    email: process.env.ADMIN_EMAIL as string,
    password: await AuthenticationUtils.hash(
      process.env.ADMIN_PASSWORD as string
    ),

    get defaultAdmin(): UserCreateInput {
      return {
        email: this.email,
        password: this.password,
      };
    },
  },
}));

export type AdminConfiguration = ConfigType<typeof adminConfiguration>;

export const InjectAdminConfig = () => Inject(adminConfiguration.KEY);
```

##### __REGISTER CONFIGURATION__

```ts
// libs/api/config/features/src/lib/registrations/business-logic-configs.registration.ts

import { adminConfiguration } from '../configs/admin.configuration';

export const businessLogicConfigs: any = [adminConfiguration];
```

##### __EXPOSE CONFIGURATION__

```ts
// libs/api/config/features/src/index.ts

export * from './lib/configs/admin.configuration';
```

### Implement default admin

##### __CONSUME CONFIGURATION__

```ts
// libs/api/data-access/core/src/lib/prisma-data.service.ts

...
import {
  InjectAdminConfig,
  AdminConfiguration,
} from '@wwwsolutions/api/config/features';
...

@Injectable()
export class PrismaDataService
  extends PrismaClient
  implements OnModuleInit, OnModuleDestroy
{
  ...
  private readonly defaultAdmin: UserCreateInput | undefined;
  ...

  constructor(
    ...
     @InjectAdminConfig()
     private readonly adminConfiguration: AdminConfiguration
    ...
  ) {
    ...
    this.defaultAdmin = this.adminConfiguration.admin.defaultAdmin;

    this.logger.log(
      `🔶 Load default admin user from .env via adminConfiguration, '${this.defaultAdmin.email}'`
    );
    ...
  }
}
```

##### __CREATE HELPER METHOD__

```ts
// libs/api/data-access/core/src/lib/prisma-data.service.ts

@Injectable()
export class PrismaDataService
  extends PrismaClient
  implements OnModuleInit, OnModuleDestroy
{

  ...
  async onModuleInit(): Promise<void> {
    ...
    await this.ensureDefaultAdminUser();
  }
  ...

  ...
  // [HELPER METHODS]
  /**
   * Ensures that default admin user exists in database,
   * if not, it creates one from from data stored in .env
   */
  private async ensureDefaultAdminUser(): Promise<boolean> {
    // Check if default admin user exists in database
    const found = await this.findUserByEmail(this.defaultAdmin!.email);

    if (found) {
      this.logger.log(`🤓 Existing default admin user: '${found.email}'`);
      return true;
    }

    // Default admin user does not exist in database, create it
    const created = await this.createUser({
      data: this.defaultAdmin!,
    });

    this.logger.log(`🤓 Created default admin user: '${created.email}'`);

    return true;
  }
  ...
}
```
