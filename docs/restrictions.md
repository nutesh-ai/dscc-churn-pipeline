# Azure for Students restrictions encountered

| Restriction hit | Error message | Solution applied |
|-----------------|---------------|------------------|
| Imposed regions (5 allowed) | Policy limits deployment to indiasouthcentral, uaenorth, eastasia, indonesiacentral, koreacentral | Intersected with the Flex Consumption list (indiasouthcentral drops out), then tested Cosmos DB capacity first: koreacentral accepted it, so it became the single project region |
| az provider register timeout | Connection to management.azure.com timed out | Re-checked state with az provider list, re-registered; all providers Registered |
| MSYS2 /tmp not visible to Azure CLI (Windows) | az: /tmp/probes.yaml does not exist | Wrote the YAML to a git-ignored project folder (.local/) instead; secrets never committed |
| Static Web Apps often outside allowed regions | policy violation at creation | Dashboard hosted as a Blob static website ($web); /api/recent CORS restricted to that origin |
| GitHub OIDC subject includes numeric owner and repo IDs | AADSTS700213: no matching federated identity record for subject 'repo:nutesh-ai@357074234/dscc-churn-pipeline@1470236313:environment:production' | Read the exact subject from the failed login log and registered a second federated credential with that subject on the same managed identity (Contributor on the resource group only) |
