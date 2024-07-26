# Azure CLI Commands Cheat Sheet
This README provides a guide to essential Azure services and their management using Azure CLI commands.<br/>

## Virtual Machines
### Basic Commands
az vm create --resource-group [rg-name] --name [vm-name] --image [image] --admin-username [user] --admin-password [password]: Creates a new virtual machine.<br/>
az vm delete --resource-group [rg-name] --name [vm-name]: Deletes a virtual machine.<br/>
az vm start --resource-group [rg-name] --name [vm-name]: Starts a virtual machine.<br/>
az vm stop --resource-group [rg-name] --name [vm-name]: Stops a virtual machine.<br/>
az vm deallocate --resource-group [rg-name] --name [vm-name]: Deallocates a virtual machine (releases resources).<br/>
az vm restart --resource-group [rg-name] --name [vm-name]: Restarts a virtual machine.<br/>
az vm show --resource-group [rg-name] --name [vm-name]: Displays information about a virtual machine.<br/>
az vm list --output table: Lists all virtual machines in the subscription.<br/>
### Disk Management
az vm disk attach --resource-group [rg-name] --vm-name [vm-name] --disk [disk-name]: Attaches an existing disk to a virtual machine.<br/>
az vm disk detach --resource-group [rg-name] --vm-name [vm-name] --disk [disk-name]: Detaches a disk from a virtual machine.<br/>
az disk update --resource-group [rg-name] --name [disk-name] --size-gb [new-size]: Resizes an existing disk.<br/>
az disk create --resource-group [rg-name] --name [disk-name] --size-gb [size] --sku [sku]: Creates a new managed disk.<br/>
az disk delete --resource-group [rg-name] --name [disk-name]: Deletes a managed disk.<br/>
az disk show --resource-group [rg-name] --name [disk-name]: Displays information about a managed disk.<br/>
az disk list --output table: Lists all managed disks in the subscription.<br/>
## Storage
### Blob Storage
az storage account create --name [account-name] --resource-group [rg-name] --location [location] --sku [sku]: Creates a new storage account.<br/>
az storage container create --name [container-name] --account-name [account-name]: Creates a new blob container.<br/>
az storage blob upload --container-name [container-name] --file [local-file] --name [blob-name] --account-name [account-name]: Uploads a file to a blob container.<br/>
az storage blob download --container-name [container-name] --name [blob-name] --file [local-file] --account-name [account-name]: Downloads a blob to a file.<br/>
az storage blob delete --container-name [container-name] --name [blob-name] --account-name [account-name]: Deletes a blob.<br/>
az storage container list --account-name [account-name] --output table: Lists all blob containers in a storage account.<br/>
az storage blob list --container-name [container-name] --account-name [account-name] --output table: Lists all blobs in a container.<br/>
## File Storage
az storage share create --name [share-name] --account-name [account-name]: Creates a new file share.<br/>
az storage file upload --share-name [share-name] --source [local-file] --path [file-path] --account-name [account-name]: Uploads a file to a file share.<br/>
az storage file download --share-name [share-name] --path [file-path] --dest [local-file] --account-name [account-name]: Downloads a file from a file share.<br/>
az storage file delete --share-name [share-name] --path [file-path] --account-name [account-name]: Deletes a file from a file share.<br/>
az storage share list --account-name [account-name] --output table: Lists all file shares in a storage account.<br/>
az storage file list --share-name [share-name] --account-name [account-name] --output table: Lists all files in a file share.<br/>
## Networking
### Virtual Networks
az network vnet create --resource-group [rg-name] --name [vnet-name] --address-prefix [prefix]: Creates a new virtual network.<br/>
az network vnet delete --resource-group [rg-name] --name [vnet-name]: Deletes a virtual network.<br/>
az network vnet subnet create --resource-group [rg-name] --vnet-name [vnet-name] --name [subnet-name] --address-prefix [prefix]: Creates a new subnet.<br/>
az network vnet subnet delete --resource-group [rg-name] --vnet-name [vnet-name] --name [subnet-name]: Deletes a subnet.<br/>
az network vnet show --resource-group [rg-name] --name [vnet-name]: Displays information about a virtual network.<br/>
az network vnet list --output table: Lists all virtual networks in the subscription.<br/>
### Network Security Groups (NSGs)
az network nsg create --resource-group [rg-name] --name [nsg-name]: Creates a new network security group.<br/>
az network nsg delete --resource-group [rg-name] --name [nsg-name]: Deletes a network security group.<br/>
az network nsg rule create --resource-group [rg-name] --nsg-name [nsg-name] --name [rule-name] --priority [priority] --direction [inbound|outbound] --access [allow|deny] --protocol [protocol] --destination-port-range [port]: Creates a new rule in a network security group.<br/>
az network nsg rule delete --resource-group [rg-name] --nsg-name [nsg-name] --name [rule-name]: Deletes a rule from a network security group.<br/>
az network nsg show --resource-group [rg-name] --name [nsg-name]: Displays information about a network security group.<br/>
az network nsg list --output table: Lists all network security groups in the subscription.<br/>
## Databases
### Azure SQL Database
az sql server create --resource-group [rg-name] --name [server-name] --location [location] --admin-user [admin] --admin-password [password]: Creates a new SQL server.<br/>
az sql db create --resource-group [rg-name] --server [server-name] --name [db-name] --service-objective [tier]: Creates a new SQL database.<br/>
az sql server delete --resource-group [rg-name] --name [server-name]: Deletes a SQL server.<br/>
az sql db delete --resource-group [rg-name] --server [server-name] --name [db-name]: Deletes a SQL database.<br/>
az sql server show --resource-group [rg-name] --name [server-name]: Displays information about a SQL server.<br/>
az sql db show --resource-group [rg-name] --server [server-name] --name [db-name]: Displays information about a SQL database.<br/>
az sql server list --output table: Lists all SQL servers in the subscription.<br/>
az sql db list --output table: Lists all SQL databases in the subscription.<br/>
### Cosmos DB
az cosmosdb create --resource-group [rg-name] --name [db-name] --kind [kind]: Creates a new Cosmos DB account.<br/>
az cosmosdb delete --resource-group [rg-name] --name [db-name]: Deletes a Cosmos DB account.<br/>
az cosmosdb show --resource-group [rg-name] --name [db-name]: Displays information about a Cosmos DB account.<br/>
az cosmosdb list --output table: Lists all Cosmos DB accounts in the subscription.<br/>
### Resource Groups
az group create --name [rg-name] --location [location]: Creates a new resource group.<br/>
az group delete --name [rg-name]: Deletes a resource group.<br/>
az group list: Lists all resource groups in the subscription.<br/>
az group show --name [rg-name]: Shows details of a resource group.<br/>
### Monitoring and Management
az monitor metrics list --resource [resource-id] --metric [metric-name]: Lists metrics for a resource.<br/>
az monitor activity-log list: Lists activity logs for the subscription.<br/>
az monitor log-analytics workspace create --resource-group [rg-name] --workspace-name [workspace-name]: Creates a new Log Analytics workspace.<br/>
az monitor log-analytics workspace delete --resource-group [rg-name] --workspace-name [workspace-name]: Deletes a Log Analytics workspace.<br/>
az monitor log-analytics workspace show --resource-group [rg-name] --workspace-name [workspace-name]: Displays information about a Log Analytics workspace.<br/>
az monitor log-analytics query --workspace [workspace-name] --query "[Kusto Query Language query]": Runs a Kusto Query Language query on a Log Analytics workspace.<br/>
Key Vault
az keyvault create --name [vault-name] --resource-group [rg-name] --location [location]: Creates a new Key Vault.<br/>
az keyvault delete --name [vault-name] --resource-group [rg-name]: Deletes a Key Vault.<br/>
az keyvault secret set --vault-name [vault-name] --name [secret-name] --value [value]: Sets a secret in Key Vault.<br/>
az keyvault secret show --vault-name [vault-name] --name [secret-name]: Shows the value of a secret.<br/>
az keyvault secret delete --vault-name [vault-name] --name [secret-name]: Deletes a secret from Key Vault.<br/>
az keyvault key create --vault-name [vault-name] --name [key-name] --kty [key-type]: Creates a key in Key Vault.<br/>
az keyvault key delete --vault-name [vault-name] --name [key-name]: Deletes a key from Key Vault.<br/>
az keyvault certificate create --vault-name [vault-name] --name [cert-name] --policy [policy]: Creates a certificate in Key Vault.<br/>
az keyvault certificate delete --vault-name [vault-name] --name [cert-name]: Deletes a certificate from Key Vault.<br/>
## App Services
### Web Apps
az webapp create --resource-group [rg-name] --plan [app-service-plan] --name [webapp-name] --runtime [runtime]: Creates a new web app.<br/>
az webapp delete --resource-group [rg-name] --name [webapp-name]: Deletes a web app.<br/>
az webapp start --resource-group [rg-name] --name [webapp-name]: Starts a web app.<br/>
az webapp stop --resource-group [rg-name] --name [webapp-name]: Stops a web app.<br/>
az webapp restart --resource-group [rg-name] --name [webapp-name]: Restarts a web app.<br/>
az webapp show --resource-group [rg-name] --name [webapp-name]: Displays information about a web app.<br/>
az webapp list --output table: Lists all web apps in the subscription.<br/>
### App Service Plans
az appservice plan create --resource-group [rg-name] --name [plan-name] --sku [sku]: Creates a new App Service plan.<br/>
az appservice plan delete --resource-group [rg-name] --name [plan-name]: Deletes an App Service plan.<br/>
az appservice plan show --resource-group [rg-name] --name [plan-name]: Displays information about an App Service plan.<br/>
az appservice plan list --output table: Lists all App Service plans in the subscription.<br/>
## Kubernetes
### Azure Kubernetes Service (AKS)
az aks create --resource-group [rg-name] --name [aks-cluster] --node-count [count] --enable-addons [addons] --kubernetes-version [version] --generate-ssh-keys: Creates a new AKS cluster.<br/>
az aks delete --resource-group [rg-name] --name [aks-cluster]: Deletes an AKS cluster.<br/>
az aks scale --resource-group [rg-name] --name [aks-cluster] --node-count [count]: Scales the number of nodes in an AKS cluster.<br/>
az aks get-credentials --resource-group [rg-name] --name [aks-cluster]: Configures kubectl to use the specified AKS cluster.<br/>
az aks show --resource-group [rg-name] --name [aks-cluster]: Displays information about an AKS cluster.<br/>
az aks list --output table: Lists all AKS clusters in the subscription.<br/>
