# Welcome to the AzureCLI wiki!

## Scripts Descriptions: 

### create_vm.bat
This script is for creating a new virtual machine using the Azure CLI on Windows. It consists of two Azure CLI commands. The first command creates a new resource group named "myResourceGroup" in the "East US" region, and the second command creates a new Ubuntu virtual machine named "myVM" within that resource group. You will need to replace 'azureuser' in the '--admin-username' parameter with your actual Azure username.  

To shut down the virtual machine using the Azure CLI on Windows, use this command to shut down the virtual machine named "myVM".
```bash
 az vm stop 
``` 
