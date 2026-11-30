# ARM, Bicep and Resource Deployment

ARM Templates • Bicep • Parameters • Variables • Resources • Dependencies • Modules • Deployment Scope • What-If • Template Conversion

ARM templates and Bicep let you define infrastructure so it can be deployed consistently. For new work, Bicep is usually easier to read and maintain while still deploying through ARM.

---

## ARM Templates and Bicep
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview

Azure Resource Manager (ARM) is the deployment and management layer for Azure resources.

**ARM templates** define resources declaratively using JSON.

**Bicep** is a declarative language that provides a more concise way to define the same Azure infrastructure. Bicep files are compiled to ARM template JSON during deployment.

| Requirement | Choice |
| --- | --- |
| Existing JSON-based deployment | ARM template |
| New infrastructure-as-code deployment | Bicep |
| Need a simpler authoring experience | Bicep |

Bicep is not a separate deployment engine. ARM still handles the deployment.

## Bicep File Structure
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/file

A Bicep file commonly contains:

```text
targetScope
param
var
resource
module
output
```

Not every file needs every section.

### Parameters
Parameters allow values to be supplied at deployment time.

```bicep
param location string = resourceGroup().location
param environment string
```

Use parameters when the same deployment needs different values between environments.

Do not create parameters for values that should always be fixed. Too many parameters make templates harder to use.

### Variables
Variables store values that are calculated or reused within the template.

```bicep
var storageName = 'st${uniqueString(resourceGroup().id)}'
```

Use variables when they improve readability or prevent repeated expressions.

### Resources
Resources define what Azure should create or configure.

```bicep
resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

The resource type and API version determine which properties are available.

Microsoft's resource reference is useful when interpreting or modifying an existing template.

**Documentation:**
https://learn.microsoft.com/azure/templates/

### Outputs
Outputs return values from a deployment.

```bicep
output storageAccountName string = storage.name
```

Use outputs when another deployment, script, or user needs a value produced by the deployment.


### ARM JSON template structure

An ARM JSON template commonly contains:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "variables": {},
  "resources": [],
  "outputs": {}
}
```

Common ARM expression equivalents:

| ARM JSON | Purpose |
| --- | --- |
| `[parameters('name')]` | Read a parameter |
| `[variables('name')]` | Read a variable |
| `[resourceId('Microsoft.Storage/storageAccounts', 'name')]` | Build a resource ID |
| `[concat('prefix-', parameters('name'))]` | Join strings |
| `dependsOn` | Declare an explicit resource dependency |

Bicep uses symbols and references instead of most bracketed ARM expressions. Both formats deploy through Azure Resource Manager; Bicep is compiled to ARM JSON.

### Parameter Decorators and Parameter Files

**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/parameters

```bicep
@description('Storage SKU')
@allowed([
  'Standard_LRS'
  'Standard_GRS'
])
param skuName string = 'Standard_LRS'

@minLength(3)
@maxLength(24)
param storageName string

@minValue(1)
@maxValue(5)
param vmCount int = 2

@secure()
param adminPassword string
```

| Bicep decorator | ARM JSON equivalent | Effect |
| --- | --- | --- |
| `@allowed([...])` | `"allowedValues"` | Any other value fails validation **before** deployment |
| `@minLength` / `@maxLength` | `"minLength"` / `"maxLength"` | String or array length |
| `@minValue` / `@maxValue` | `"minValue"` / `"maxValue"` | Integer range |
| `@secure()` | `"type": "securestring"` / `"secureObject"` | Value isn't logged or shown in deployment history |
| `@description` | `"metadata": { "description": ... }` | Documentation only |

A parameter **with a default** is optional. One **without** a default must be supplied, or the deployment fails (the portal prompts for it).

Supplying values:

```bash
az deployment group create -g RG1 --template-file main.bicep --parameters main.bicepparam
az deployment group create -g RG1 --template-file azuredeploy.json --parameters @azuredeploy.parameters.json
az deployment group create -g RG1 --template-file main.bicep --parameters vmCount=3 skuName=Standard_GRS
```

A `.bicepparam` file starts with `using './main.bicep'`. A JSON parameter file holds `"parameters": { "vmCount": { "value": 3 } }`. Secrets can be pulled from Key Vault with `getSecret()` in `.bicepparam`, or a `"reference"` to Key Vault in JSON.

### Common Functions in Exhibits

| Function | Returns |
| --- | --- |
| `resourceGroup().location` | The resource group's region; a common default for `location` |
| `subscription().subscriptionId` | The current subscription ID |
| `uniqueString(resourceGroup().id)` | A deterministic 13-character hash, the same every time for the same input. Used for globally unique names |
| `concat('a', 'b')` / Bicep `'${a}${b}'` | String joining |
| `resourceId('Microsoft.Network/virtualNetworks', 'VNet1')` | A resource ID (Bicep normally uses `vnet.id`) |
| `copyIndex()` / `copyIndex(1)` | The loop index, starting at 0, or at the given offset |
| `newGuid()` | A new GUID; only allowed as a parameter default |

## Loops and Conditions

**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/templates/copy-resources · https://learn.microsoft.com/azure/azure-resource-manager/bicep/loops

ARM JSON copy loop:

```json
{
  "type": "Microsoft.Network/networkInterfaces",
  "name": "[concat('nic-', copyIndex(1))]",
  "copy": { "name": "nicLoop", "count": "[parameters('vmCount')]", "mode": "Parallel" }
}
```

- `count` = number of resources created. With `vmCount = 3` this creates **3** NICs.
- `copyIndex()` starts at **0**; `copyIndex(1)` starts at **1**. So the names here are `nic-1`, `nic-2`, `nic-3`.
- `mode` is `Parallel` (default) or `Serial`, with `batchSize` for serial batches.
- The maximum `count` is 800. A count of 0 deploys nothing.

Bicep equivalents:

```bicep
resource nics 'Microsoft.Network/networkInterfaces@2023-09-01' = [for i in range(1, vmCount): {
  name: 'nic-${i}'
  location: location
  properties: { ... }
}]

param deployDiag bool = false
resource diag 'Microsoft.Storage/storageAccounts@2023-05-01' = if (deployDiag) {
  name: 'diag${uniqueString(resourceGroup().id)}'
  ...
}
```

`range(start, count)` takes a **start and a count**, not an end value: `range(1, 3)` gives 1, 2, 3. A conditional resource (`if`, or `"condition"` in JSON) is skipped when false, and in **Complete** mode a skipped resource can be deleted.

## Referencing Existing Resources

```bicep
resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' existing = {
  name: 'VNet1'
  scope: resourceGroup('RG-Network')
}

output subnetId string = vnet.properties.subnets[0].id
```

`existing` creates a reference to a resource that's already deployed so you can read its properties. **It doesn't deploy or change it.** `scope` points to another resource group or subscription.

## Dependencies
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/resource-dependencies

ARM determines deployment dependencies between resources.

Bicep usually creates an implicit dependency when one resource references another:

```bicep
resource app '...' = {
  properties: {
    storageId: storage.id
  }
}
```

An explicit `dependsOn` is only needed when the dependency cannot be inferred.

Avoid unnecessary `dependsOn`. It can make deployments more sequential than required.

ARM can deploy independent resources in parallel.

## Modules
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/modules

Bicep modules allow a larger deployment to be split into reusable components.

For example:

```text
main.bicep
├── network.bicep
├── storage.bicep
└── compute.bicep
```

Use modules when a deployment becomes difficult to understand or when a component needs to be reused.

Do not split a small deployment into modules just for the sake of structure.

## Deployment Scope
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-to-resource-group

ARM/Bicep deployments can target:

- Resource group
- Subscription
- Management group
- Tenant

The deployment scope determines where the deployment is executed and which resources can be deployed directly at that scope.

For example:

```text
Resource group → resources in the resource group
Subscription   → subscription-level resources and resource groups
Management group → management-group scoped resources
Tenant         → tenant-level resources
```

A resource can also be deployed to a different scope from the deployment scope when the template is written to target that scope and the required permissions are available.

## Deploying Templates
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-cli

You can deploy ARM templates and Bicep files through the Azure portal, Azure CLI, Azure PowerShell, or other ARM-supported tools.

A Bicep file declares its scope with `targetScope`. The default is `'resourceGroup'`. Creating **resource groups** needs `targetScope = 'subscription'` and `az deployment sub create --location <region>`. The location is where deployment metadata is stored. Modules then deploy into those groups with `scope: resourceGroup('rg-name')`.

For Azure CLI, the deployment command reflects the target scope:

```text
az deployment group create   → resource group
az deployment sub create     → subscription
az deployment mg create      → management group
az deployment tenant create  → tenant
```

The person or service principal deploying the template needs the required permissions on the target resources and deployment resource.

## What-If
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-what-if

Use **what-if** to preview the changes a template would make before deployment.

Typical results include:

```text
+ Create
~ Modify
- Delete
```

What-if does not change the environment.

Use it when:

- Modifying an existing deployment
- Reviewing a template before production deployment
- Checking whether a change will delete or modify resources

What-if is especially useful when the template's effect is not obvious from the code.

## Deployment Modes
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/templates/deployment-modes

**Incremental** deployment adds or updates resources defined in the template without deleting unrelated resources.

**Complete** mode can delete resources in the resource group that are not included in the template. Microsoft now marks complete mode as not recommended and says it will be gradually deprecated. Use **deployment stacks** when deletion of resources through deployment is required.

For exam questions, the important distinction is:

- Incremental → existing resources not in the template are normally left alone
- Complete → can remove resources not defined by the template

Use what-if before a deployment where deletion is possible.


**Complete mode edge cases:** Incremental is the default. Complete mode evaluates resources in the target resource group; it does not clean up unrelated resource groups. A resource with a false `condition` can be treated as absent and deleted in complete mode when using deployment API version `2019-05-10` or later. A resource-group lock can prevent deletion. Complete mode is not recommended for new deployments; consider deployment stacks for controlled lifecycle management.

## Exporting and Converting Templates
**Documentation:**
https://learn.microsoft.com/azure/azure-resource-manager/bicep/decompile

Azure can export an existing deployment as an ARM template.

You can also convert an ARM JSON template to Bicep:

```text
ARM JSON
   ↓
Bicep decompile
   ↓
Bicep
```

The conversion gives you a starting point, but the resulting Bicep should still be reviewed and cleaned up.

| Task | Command or place |
| --- | --- |
| Bicep → ARM JSON | `az bicep build --file main.bicep` |
| ARM JSON → Bicep | `az bicep decompile --file azuredeploy.json` |
| Export a whole resource group | Portal: resource group → **Export template**, or `az group export -n RG1` |
| Export one past deployment | Resource group → **Deployments** → select the deployment → **Template** |
| Reuse a template from a central place | **Template specs** (`az ts create`), versioned and shared with RBAC |

Exporting a resource group captures the current state, but not every resource type or property can be exported. Exporting from deployment history gives the exact template that was used. Deployment history keeps up to **800 deployments per resource group**, and older entries are deleted automatically.

> **EXAM TIP**
> Existing ARM JSON → convert/decompile to Bicep.
> Existing deployment → export an ARM template.
> Need to see the impact before deployment → what-if.

## Interpreting an Existing Template
When reading an ARM template or Bicep file, follow the dependency chain rather than reading every property individually.

```text
Parameters
    ↓
Variables
    ↓
Resources
    ↓
Dependencies
    ↓
Outputs
```

For Bicep, symbolic resource names make relationships easier to identify.

## Numbers Worth Knowing

| Item | Value |
| --- | --- |
| `copyIndex()` start | 0 (`copyIndex(1)` starts at 1) |
| Max copy loop `count` | 800 |
| Deployment history per resource group | 800 (oldest removed automatically) |
| `uniqueString()` output | 13 characters, deterministic |
| Default deployment mode | Incremental |
| Default Bicep `targetScope` | `resourceGroup` |

## Common Pitfalls
- Off-by-one errors with `copyIndex()` (0-based) and `range(start, count)`.
- Passing a value that isn't in `@allowed`/`allowedValues`; validation fails before anything deploys.
- Trying to create resource groups from a resource-group-scoped deployment.
- Assuming `existing` creates or updates the referenced resource.
- Treating Bicep as a separate deployment engine from ARM. Bicep is compiled to ARM template JSON and deployed through ARM.
- Assuming Bicep and ARM templates have different Azure capabilities. Bicep provides the same underlying ARM capabilities with a different authoring syntax.
- Adding `dependsOn` everywhere. References between resources usually create implicit dependencies.
- Assuming resources are always deployed sequentially. Independent resources can be deployed in parallel.
- Confusing deployment scope with resource group scope.
- Assuming what-if changes the environment. It only previews the expected changes.
- Using complete mode without considering resources that are not present in the template.
- Assuming exporting an existing deployment produces an ideal production-ready template. Exported templates may need cleanup and modification.
- Treating Bicep decompilation as a perfect conversion that never needs review.
- Adding parameters for every value. Parameters should represent values that genuinely need to vary.
- Creating modules for every small resource. Modularisation is useful when it improves reuse or manageability.

## Design Considerations
Start with the deployment requirement:

- New infrastructure as code → Bicep
- Existing ARM JSON → interpret or convert to Bicep
- Reusable deployment components → Bicep modules
- Different values between environments → parameters
- Calculated/reused values → variables
- Need deployment results → outputs
- Need to preview changes → what-if
- Need to understand an existing environment → export the deployment/template where appropriate

Keep deployments declarative: describe the resource state you want, rather than scripting each creation step.

Prefer implicit dependencies where they are sufficient. ARM can then work out the deployment order and run independent resources in parallel.

Make templates reusable, but avoid splitting them into so many modules that the overall deployment becomes difficult to follow.

The key distinction is **define the desired state vs execute a sequence of commands**. ARM and Bicep describe the desired Azure resources; Azure Resource Manager determines how to deploy them.
