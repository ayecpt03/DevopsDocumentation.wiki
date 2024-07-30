# Azure CLI Commands Cheat Sheet
This README provides a comprehensive guide to essential Azure CLI commands for managing users, groups, roles, virtual machines, networking, and object storage.<br/>

## Identity and Access Management (IAM)
### Users
az ad user create --display-name [name] --user-principal-name [email] --password [password]: Creates a new Azure AD user.<br/>
az ad user delete --id [user-id]: Deletes an Azure AD user.<br/>
az ad user show --id [user-id]: Shows details of an Azure AD user.<br/>
az ad user list: Lists all Azure AD users.<br/>
### Groups
az ad group create --display-name [group-name] --mail-nickname [mail-nickname]: Creates a new Azure AD group.<br/>
az ad group delete --group [group-id]: Deletes an Azure AD group.<br/>
az ad group show --group [group-id]: Shows details of an Azure AD group.<br/>
az ad group list: Lists all Azure AD groups.<br/>
### Roles
az role assignment create --assignee [principal-id] --role [role-name]: Assigns a role to a user, group, or service principal.<br/>
az role assignment delete --assignee [principal-id] --role [role-name]: Removes a role assignment.<br/>
az role assignment list: Lists all role assignments.<br/>
az role definition create --role-definition [role-definition-file]: Creates a custom role definition.<br/>
## Virtual Machines
az vm create --resource-group [rg-name] --name [vm-name] --image [image] --admin-username [username] --admin-password [password]: Creates a new virtual machine.<br/>
az vm delete --resource-group [rg-name] --name [vm-name]: Deletes a virtual machine.<br/>
az vm start --resource-group [rg-name] --name [vm-name]: Starts a virtual machine.<br/>
az vm stop --resource-group [rg-name] --name [vm-name]: Stops a virtual machine.<br/>
az vm restart --resource-group [rg-name] --name [vm-name]: Restarts a virtual machine.<br/>
az vm show --resource-group [rg-name] --name [vm-name]: Shows details of a virtual machine.<br/>
az vm resize --resource-group [rg-name] --name [vm-name] --size [size]: Resizes a virtual machine.<br/>
## Networking Basics
az network vnet create --resource-group [rg-name] --name [vnet-name] --address-prefix [prefix]: Creates a virtual network.<br/>
az network vnet show --resource-group [rg-name] --name [vnet-name]: Shows details of a virtual network.<br/>
az network nsg create --resource-group [rg-name] --name [nsg-name]: Creates a network security group.<br/>
az network nsg rule add --resource-group [rg-name] --nsg-name [nsg-name] --name [rule-name] --protocol [protocol] --priority [priority] --destination-port-ranges [port-ranges] --access [allow/deny]: Adds a rule to a network security group.<br/>
az network public-ip create --resource-group [rg-name] --name [public-ip-name]: Creates a public IP address.<br/>
az network lb create --resource-group [rg-name] --name [lb-name] --sku [sku] --frontend-ip-name [frontend-name] --backend-pool-name [backend-name]: Creates a load balancer.<br/>
## Object Storage
az storage account create --name [storage-account-name] --resource-group [rg-name] --location [location] --sku [sku]: Creates a storage account.<br/>
az storage account delete --name [storage-account-name] --resource-group [rg-name]: Deletes a storage account.<br/>
az storage container create --name [container-name] --account-name [storage-account-name]: Creates a blob container.<br/>
az storage blob upload --container-name [container-name] --name [blob-name] --file [file-path] --account-name [storage-account-name]: Uploads a file to a blob.<br/>
az storage blob download --container-name [container-name] --name [blob-name] --file [file-path] --account-name [storage-account-name]: Downloads a file from a blob.<br/>
az storage blob delete --container-name [container-name] --name [blob-name] --account-name [storage-account-name]: Deletes a blob.<br/>
az storage account keys list --resource-group [rg-name] --account-name [storage-account-name]: Lists the access keys for a storage account.<br/>
## Disk Management
az disk create --resource-group [rg-name] --name [disk-name] --size-gb [size] --sku [sku]: Creates a new managed disk.<br/>
az disk delete --resource-group [rg-name] --name [disk-name]: Deletes a managed disk.<br/>
az disk show --resource-group [rg-name] --name [disk-name]: Shows details of a managed disk.<br/>
az disk update --resource-group [rg-name] --name [disk-name] --size-gb [size]: Updates the size of a managed disk.<br/>
### Examples: Disk update
Pre-requisite: <br/>
Azure CLI
1. Shutdown server <br/> az vm deallocate--subscription --resource-group --name 

2. Create a snapshot <br/> az snapshot create --name --source --resource-group --subscription --incremental false

3. Increase disk <br/> az disk update --resource-group [rg-name] --name [disk-name] --size-gb [size]
4. Power on server <br/> az vm start --name --resource-group  --subscription 


az vm disk attach --resource-group [rg-name] --vm-name [vm-name] --disk [disk-name]: Attaches a managed disk to a virtual machine.<br/>
az vm disk detach --resource-group [rg-name] --vm-name [vm-name] --disk [disk-name]: Detaches a managed disk from a virtual machine.<br/>


