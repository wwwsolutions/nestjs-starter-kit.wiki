# How to register integration

1) Set environment variables in `.env.development#API_*`

2) Register/unregister configurations

   `integration-configs.ts#apiIntegrationConfigs<Array>`

3) Register/unregister integration

   `integration.ts#integrationModule`

4) Register/unregister domains

   `domains.ts#domainModules<Array>`
