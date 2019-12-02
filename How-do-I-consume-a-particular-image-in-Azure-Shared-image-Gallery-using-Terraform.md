## How do I consume a particular image using Terraform ?

As the Shared image gallery is in different subscriptions (Shared Services), Developer would not have access to this subscription, hence Terraform will not able to access resources to consume.

#### Below are the steps to be followed to setup :-

1.	Request the APT team to provide the Access to the Shared image gallery to the consume the Security Hardened Images


2.	Once image is shared,  make below configurations in the Terraform .

1.	Setup additional Provider as shown below.

Set the Subscription ID based on the environment you working.
````
provider "azurerm" {
   Shared image gallery subscription details
  alias = "sharedimage"
  subscription_id = "XXXXXX"
  tenant_id       = "e11fd634-26b5-47f4-8b8c-908e466e9bdf"
}
````

|   ENV| Gallery Name  |  RG Name |  Sub Name  | Sub ID  |
|---    |---           |---       |---         |---      |
| PROD  | 	rg-ss-prod-image-gallery  | rg-ss-prod-image-gallery  | Shared Services  |  3a226612-8482-44b3-8a51-a0921cfaeba4 |
| Test /Dev |	sig_ss_td	rg-ss-td-image-gallery |	Shared Services Test /Dev | e64d285b-6ba6-4af7-b3d5-172e4ce5fa55


2.	Create Data resource for Shared image gallery as shown below.

````
data "azurerm_shared_image" "custom" {
  provider = "azurerm.sharedimage"
  name                = "<image you need>"
  gallery_name        = "<gallery name as per environment>"
  resource_group_name = "<resource group name as per environment>"
}
````

3.	Update Virtual machine resource to use the shared image as shown below.
````
resource "azurerm_virtual_machine" "linuxvm" {
  name                  = "${module.vars.vmname}lnxvm"
  location              = azurerm_resource_group.resource_group.location
  resource_group_name   = azurerm_resource_group.resource_group.name
storage_image_reference {
    id = data.azurerm_shared_image.custom.id
  }
}
`````

When you run the Terraform plan, you should able see the image use for provisioning the VM.

![](sharedimage.png)
