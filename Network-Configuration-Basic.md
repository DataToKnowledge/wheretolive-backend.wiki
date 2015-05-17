Setup a Multi Subscription VPN Azure
------------

Basing on the documentation at [this page](https://msdn.microsoft.com/en-us/library/azure/jj156007.aspx) we should use the Cloud-Only virtual network. In the following we will analyze the best solution.

# Goal
create a VN network that allows us to connect multiple subscriptions together. Thanks to this we can setup a mesosphere cluster and all the other services.

# Base Architecture

The base architecture will be composed by two masters with static ip-address and N slaves with random ip address but with a static VN address. The masters and the slaves will be in a private network.

# VPN Configurations

## Cloud-Only VN configuration

Cloud-Only VN are VNets that don't user a [virtual network gateway](https://msdn.microsoft.com/en-us/library/azure/jj156210.aspx) and thus it can't allow us to connect a network outside to Azure. Indeed, the only way to connect an external network to a Cloud-only VN is through a public endpoint, which is the idea that we defined in the [Base Architecture](). 
With Cloud-Only VN we don't need:

1. To coordinate IP address ranges of the VPN to external networks
2. To configure a VPN device

If after we need to create a [Cross-Premises VPN]() we have to create a new VNet with this configuration and then redeploy all the cloud services and VMs to the new VNet. Don’t use this procedure to create a virtual network that will later be connected other VNets or local networks. If you want to create a secure cross-premises or hybrid connection, see About Virtual Network Secure Cross-Premises Connectivity. If you want to create a virtual network that connects to another virtual network, see Configure a VNet to VNet Connection.

### [Creating a Cloud-Only Virtual Network](https://msdn.microsoft.com/en-us/library/azure/dn631643.aspx)
When you create a virtual network, your services and VMs within the VNet can communicate securely with each other without having to go out through the Internet.

**Steps**

1. click on the new button on the low left corner
2. Create a Network Service -> Virtual Network
3. Click Custom Create to begin the configuration wizard.
4. Create a new VN with name 'NothEUVNet' and with location NorthEurope
5. Click on the right arrow
6. On *DNS Servers and VPN Connectivity* we don't need to do anything since azure provide a basic DNS resolution. We can add this configuration after via [Name Resolution (DNS)](https://msdn.microsoft.com/en-us/library/azure/jj156088.aspx)
7. Once the VN is created we can create VMs and PaaS instances within the VN.
8. Be sure to select **From Gallery** when creating a new VM in order to have the option of selecting your virtual network.****

Unfortunately this kind of network does not work in out setting, because it works only for a single subscription.





## Cross-Premises VN Configuration

This kind of configuration is more flexible since it allows us to create:
1. multi-site configurations
2. VNet to VNet configurations
3. ExpressRoute connections
and a combination of multiple types. On the contrary this configuration is more complex with respect to the Cloud-Only virtual network.




## Conclusion

After an evaluation of the network configuration there are several concerns.
1. VMs in the same zone such as North Europe, Central US can see each other
2. VNet are useful only if you need to make vms from different area to communicate each other
3. There is documentation on how to create a VNet-to-VNet network but anyone analyze how to create a multiple network configuration apart [this](https://msandbu.wordpress.com/2014/10/20/multiple-vnet-site-to-site-configuration-in-microsoft-azure/).
4. Now We are going to create VMs in the same area that is West Europe that is in Netherland, NorthEurope is in Ireland.
5. We need to setup another task to evaluate how to create a secure multi-subscription network

