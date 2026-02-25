### Parameters[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=parameters)

1.  **`location`**
    *   **Type**: `string`
    *   **Description**: Defines the Azure region where all resources will be deployed. The default is set to the location of the resource group.
    *   **Default Value**: `resourceGroup().location`
2.  **`tags`**
    *   **Type**: `object`
    *   **Description**: Tags applied to all resources for identification and management. Default tag is `{'IaaS|PaaS': 'PaaS'}`.
3.  **`adminUsername`**
    *   **Type**: `string`
    *   **Description**: Username for the admin account on the Jumphost Virtual Machine (VM).
    *   **Required**: Yes
4.  **`adminPassword`**
    *   **Type**: `secure()`
    *   **Description**: Password for the admin account on the Jumphost VM. It must be at least 8 characters long.
    *   **Required**: Yes
5.  **`secret`**
    *   **Type**: `secure()`
    *   **Description**: A secret value to be used within other resources, like Key Vault.

* * *

### Modules[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=modules)

Each module defines the deployment of specific Azure resources. Below are descriptions of each module used:

#### 1. **Network Security Group (NSG) Modules**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=1.-**network-security-group-(nsg)-modules**)

*   **`nsg`**: Deploys a Network Security Group for the application subnet.
*   **`nsg2`**: Deploys a Network Security Group for the data subnet.
*   **`nsg3`**: Deploys a Network Security Group for the management subnet.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`nsgName`**: The name of the NSG to deploy.

#### 2. **Virtual Network (VNet) Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=2.-**virtual-network-(vnet)-module**)

*   **`vnet`**: Deploys a virtual network with multiple subnets for different purposes: application, data, and management.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`virtualNetworkName`**: Name of the virtual network.
*   **`vnetAddressPrefix`**: The address range for the VNet (e.g., `10.0.0.0/16`).
*   **`networkSecurityGroupId`**: NSG IDs for application, data, and management subnets.

#### 3. **Private DNS Zone Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=3.-**private-dns-zone-module**)

*   **`paasprivatednszone`**: Deploys a private DNS zone linked to the VNet.  
    Parameters:
*   **`tags`**: Tags applied to all resources.
*   **`privateDnsZoneName`**: The name of the DNS zone (e.g., `paasdnszone.local`).
*   **`virtualNetworkId`**: The ID of the VNet to link the DNS zone to.

#### 4. **Virtual Machine (VM) Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=4.-**virtual-machine-(vm)-module**)

*   **`vm`**: Deploys a Jumphost virtual machine (VM) in the management subnet with specific configurations (e.g., Trusted Launch, OS version).  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`vmName`**: Name of the VM.
*   **`adminUsername`**: Admin username for the VM.
*   **`adminPassword`**: Admin password for the VM.
*   **`subnetId`**: ID of the management subnet for the VM.

#### 5. **SQL Database Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=5.-**sql-database-module**)

*   **`sql`**: Deploys a SQL server with a database in the data subnet.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`serverName`**: Name of the SQL server.
*   **`adminUsername`**: Admin username for the SQL server.
*   **`adminPassword`**: Admin password for the SQL server.
*   **`tier`**: The performance tier (e.g., `standard`).
*   **`sqlDBName`**: Name of the SQL database.
*   **`subnetId`**: ID of the data subnet for the database.

#### 6. **Application Insights Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=6.-**application-insights-module**)

*   **`applicationinsights`**: Deploys Application Insights for monitoring and logging.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`logAnalyticsWorkspaceName`**: Name of the associated Log Analytics workspace.

#### 7. **App Service Plan Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=7.-**app-service-plan-module**)

*   **`aps`**: Deploys an App Service Plan for hosting web applications.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`webAppName`**: Name of the web application.
*   **`appServicePlanName`**: Name of the App Service Plan.
*   **`sku`**: The SKU (e.g., `B1`).
*   **`linuxFxVersion`**: The runtime version (e.g., `PYTHON|3.12`).
*   **`AppInsightsID`**: The ID of the Application Insights instance.
*   **`keyVaultName`**: Name of the Key Vault for secret management.

#### 8. **Function App Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=8.-**function-app-module**)

*   **`funcionapp`**: Deploys a function app for serverless computing.  
    Parameters:
*   **`location`**: The Azure region for the deployment.
*   **`tags`**: Tags applied to all resources.
*   **`linuxFxVersion`**: The runtime version (e.g., `Python|3.11`).
*   **`serverFarmId`**: ID of the App Service Plan.
*   **`functionSubnetId`**: ID of the subnet for the function app.

#### 9. **Key Vault Module**[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=9.-**key-vault-module**)

*   **`keyvault`**: Deploys an Azure Key Vault for managing secrets and keys.  
    Parameters:
*   **`keyVaultName`**: Name of the Key Vault.
*   **`tags`**: Tags applied to all resources.
*   **`tenantId`**: Tenant ID for the subscription.
*   **`secretName`**: Name of the secret stored in the Key Vault.
*   **`secretValue`**: The value of the secret.

* * *

### Summary[](https://dev.azure.com/vandelab/Stage%20-%20Manu/_wiki/wikis/Stage---Manu.wiki/1/Test-Wiki-Azure?anchor=summary)

This Bicep template automates the deployment of multiple Azure resources, including VMs, network components, databases, application services, and security solutions. By using parameters and modular components, it allows for flexible and scalable infrastructure setup, with the ability to configure each resource individually and apply consistent tags and settings across the environment.