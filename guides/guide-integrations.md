# Guide - Integrations

## Implement an Integration

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

## Create a Domain

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### *>* `apps/api/src/main.ts`

### *>* `libs/api/integrations`

- generate **new integration lib**

### *>* `libs/api/config/app/src/lib/constants/api.constants.ts`

- edit **ApiIntegrationType** enum

### *>* `.env.*`

- edit **API_TYPE**
- edit **API_INTEGRATION_TYPE**

### *>* `validation files`

- set **API_TYPE**
- set API_INTEGRATION_TYPE


### *>* `.env files`

### *>* `.env files`

##### *Generate library*

```bash
nx generate xxx
```

##### *Install Dependencies*

```bash
npm install xxx
```

##### *Usage*

```bash
nx run xxx
```

#### `libs/api/config/`app

<!-- ##### *Create >* [`project.json`](xxxxxx) -->
##### *Edit >* [`project.json`](xxxxxx)
<!-- ##### *Delete >* `project.json` -->

#### `libs/api/config/`app`/src`

<!-- ##### *Create >* [`index.ts`](xxxxxx) -->
##### *Edit >* [`index.ts`](xxxxxx)
<!-- ##### *Delete >* `index.ts` -->

#### `libs/api/config/`app`/src/lib`

<!-- ##### *Create >* [`api-config-app.module.ts`](xxxxxx) -->
##### *Edit >* [`api-config-app.module.ts`](xxxxxx)
<!-- ##### *Delete >* `api-config-app.module.ts` -->

##### *Create >* [`constants.ts`](xxxxxx)
<!-- ##### *Edit >* [`constants.ts`](xxxxxx) -->
<!-- ##### *Delete >* `constants.ts` -->

##### *Create >* [`validation.schema.ts`](xxxxxx)
<!-- ##### *Edit >* [`validation.schema.ts`](xxxxxx) -->
<!-- ##### *Delete >* `validation.schema.ts` -->

#### `libs/api/config/`app`/src/lib/configs`

##### *Create >* [`environment.configuration.ts`](xxxxxx)
<!-- ##### *Edit >* [`environment.configuration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `environment.configuration.ts` -->

##### *Create >* [`app.configuration.ts`](xxxxxx)
<!-- ##### *Edit >* [`app.configuration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `app.configuration.ts` -->

##### *Create >* [`cache.configuration.ts`](xxxxxx)
<!-- ##### *Edit >* [`cache.configuration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `cache.configuration.ts` -->

##### *Create >* [`winston.configuration.ts`](xxxxxx)
<!-- ##### *Edit >* [`winston.configuration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `winston.configuration.ts` -->

---

### *>* `api-config-features`

##### *Generate library*

```bash
nx generate xxx
```

##### *Install Dependencies*

```bash
npm install xxx
```

##### *Usage*

```bash
nx run xxx
```

#### `libs/api/config/`features

<!-- ##### *Create >* [`project.json`](xxxxxx) -->
##### *Edit >* [`project.json`](xxxxxx)
<!-- ##### *Delete >* `project.json` -->
#### `libs/api/config/`features`/src`

<!-- ##### *Create >* [`index.ts`](xxxxxx) -->
##### *Edit >* [`index.ts`](xxxxxx)
<!-- ##### *Delete >* `index.ts` -->

#### `libs/api/config/`features`/src/lib`

<!-- ##### *Create >* [`api-config-features.module.ts`](xxxxxx) -->
##### *Edit >* [`api-config-features.module.ts`](xxxxxx)
<!-- ##### *Delete >* `api-config-features.module.ts` -->

##### *Create >* [`features-config.registration.ts`](xxxxxx)
<!-- ##### *Edit >* [`features-config.registration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `features-config.registration.ts` -->

##### *Create >* [`integration-config.registration.ts`](xxxxxx)
<!-- ##### *Edit >* [`integration-config.registration.ts`](xxxxxx) -->
<!-- ##### *Delete >* `integration-config.registration.ts` -->

##### *Create >* [`validation.schema.ts`](xxxxxx)
<!-- ##### *Edit >* [`validation.schema.ts`](xxxxxx) -->
<!-- ##### *Delete >* `validation.schema.ts` -->

---

### *>* `api-config-codegen`

#### `libs/api/config/`codegen

##### *Generate library*

```bash
nx generate xxx
```

##### *Install Dependencies*

```bash
npm install xxx
```

##### *Usage*

```bash
nx run xxx
```

---

### *>* `api-config-docker`

#### `libs/api/config/`docker

##### *Generate library*

```bash
nx generate xxx
```

##### *Install Dependencies*

```bash
npm install xxx
```

##### *Usage*

```bash
nx run xxx
```

---

## Core Layer

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

### *>* `api-core`

#### `libs/api/core`

##### *Generate library*

```bash
nx generate xxx
```

##### *Install Dependencies*

```bash
npm install xxx
```

##### *Usage*

```bash
nx run xxx
```

---

## Data Layer

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

---

## Domain/Business-logic Layer

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

---

## Integration Layer

Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.

---
