#  Don't move, Azure Arc is coming to you! – Jean-Loup & Azure

Having had the opportunity to participate in a joint event between TD SYNNEX, Microsoft and DELL and dedicated to Azure Stack HCI, I was able to take an interest in the service that works in the shadows: **Azure Arc**. Opening Azure to IT sites other than their own data centers is essential, many IT architectures are in fact based on local servers, or are already hosted by other Cloud providers.

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/d8a2de095589.png)](/wp-content/uploads/2022/12/image-225.png)

In this article, we will take together several methods of very easy integration of servers with the **Azure Arc** service. We will take this opportunity to take a look at the features available for free or for a fee on the deployed Arc resources.

### What is Azure Arc?

> Azure Arc is a gateway that extends the Azure platform to help you build applications and services with the flexibility to operate in data centers, at the edge, and in multi-cloud environments.
> 
> [Microsoft](https://azure.microsoft.com/fr-fr/products/azure-arc/#overview)

### How much does Azure Arc cost?

Basically, Azure Arc costs [nothing](https://azure.microsoft.com/fr-fr/pricing/details/azure-arc/). It allows you to perform the following actions without spending a single cent:

- Azure Arc resource inventories
- Access and security via the allocation of RBAC rights
- Management via the Windows Admin Center tool

But certain ancillary services require payment:

- SQL Server with Azure Arc
-Defender for Cloud
- Azure Policy Guest Configuration
-Azure Insights
- Logs
- …

### Can I test Azure Arc myself with an Azure VM?

No, this is not possible that easily: Azure does not allow a virtual machine from the Microsoft Marketplace to be directly integrated into Azure Arc:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8c25f494c750.png)](/wp-content/uploads/2022/12/image-212.png)

However, not everyone has an IT infrastructure ready to serve as a guinea pig for testing Azure Arc. This is why Microsoft offers [Azure Arc Jumpstart](https://azurearcjumpstart.io/).

> The Jumpstart provides step-by-step guides for independent Azure Arc scenarios that incorporate as much automation as possible, detailed screenshots and code samples, and a rich, comprehensive experience when getting started with the Azure Arc platform.
> 
> [azurearcjumpstart.io](https://azurearcjumpstart.io/)

Having tested a few of them, it’s very easy and very well explained.

For my part, I offer you an alternative via an easy exercise to integrate servers on Azure Arc via the use of resources only hosted on Azure.

### Step 0 – Reminder of prerequisites:

The following prerequisites are required to complete this Azure Arc demo:

- A Microsoft tenant
- A valid Azure subscription

### Step I – Deploying a resource template:

To create resources that can be integrated into Azure Arc, I use a template developed by Microsoft and available from **GitHub**: **[Line-of-business application migration](https://github.com/microsoft/MCW-Line-of-business-application-migration/blob/master/Hands-on%20lab/HOL%20step-by%20step%20-%20Line-of-business%20application%20migration.md#solution-architecture)**: basically, this template is intended to test the **Azure Migrate** service.

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/65beace3b07f.png)](/wp-content/uploads/2022/12/image-123.png)

The latter allows you to deploy a Hyper-V server, in which there is a web application distributed across several virtual machines and an SQL database.

Only the initial part, framed in red, interests us for Azure Arc:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/f0dc93d58dac.png)](/wp-content/uploads/2022/12/image-133.png)

With this template, we will therefore deploy a virtual machine **Standard D8s v3 (8 vCPU, 32 GB memory)** with a Hyper-V role. The latter will host 4 virtual machines:

- Windows Server 2016 + SQL Server 2016
- Windows Server 2012 Web Frontend
- Windows Server 2012 Web Frontend
-Ubuntu WAF

As announced above, we will only focus on the first step: [**deployment of the web application via the Hyper-V virtual machine**](https://github.com/microsoft/MCW-Line-of-business-application-migration/blob/master/Hands-on%20lab/Before%20the%20HOL%20-%20Line-of-business%20application%20migration.md)

To do this, click here to load the template configuration directly into your tenant:

![](images/9588c7a94b64.png)

Complete the following fields and **continue**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/881c62af6665.png)](/wp-content/uploads/2022/12/image-125.png)

*Default:*   
Username **demouser***   
The *password **demo!pass123***

Start the creation and wait about an hour:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a886b75a8ebd.png)](/wp-content/uploads/2022/12/image-126.png)

*Allow at least one hour from the start of template deployment to cover script execution.

**Note**: Deploying the template takes approximately 6-7 minutes. Once the model deployment is complete, several additional scripts are run to bootstrap the lab environment.

Obtain the following public IP address:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/cde0f19caad8.png)](/wp-content/uploads/2022/12/image-127.png)

Open a new tab from your internet browser with this. You should see a website displaying fictitious hotel reservations:[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/39e2120da2d7.png)](/wp-content/uploads/2022/12/image-128.png)

*A successfully completed deployment should show you this page.*

Delete the second resource group intended for Azure Migrate testing. We will not use it in our testing on Azure Arc:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/fe33617574a6.png)](/wp-content/uploads/2022/12/image-129.png)

Open the **SmartHotelHost** virtual machine and click on **Bastion**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/28d1dcce4e7b.png)](/wp-content/uploads/2022/12/image-131.png)

The Bastion service is not created, launch its deployment with the default configuration:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/9efea392221b.png)](/wp-content/uploads/2022/12/image-213.png)

Don't wait until Bastion deployment is complete to continue.

### Step II – Configuring Azure Arc

Configuring Azure Arc is very quick, use the Azure search bar to find the **Azure Arc** service:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/bf84b8db8844.png)](/wp-content/uploads/2022/12/image-135.png)

Before we begin onboarding virtual machines to Azure Arc, we'll create a service principal dedicated to this task. This service principal will be used for automatic authentication during the resource onboarding process in Azure Arc.

Click in the following menu:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a305d74f6fbb.png)](/wp-content/uploads/2022/12/image-136.png)

Click **Create**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/47570734b5c6.png)](/wp-content/uploads/2022/12/image-137.png)

Complete the fields, then click **Create**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/e48071b88c3c.png)](/wp-content/uploads/2022/12/image-165.png)

Be sure to copy the Service Principal **ID** and **Secret** into a notepad:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/70741fe143de.png)](/wp-content/uploads/2022/12/image-166.png)

Return to the **Azure Arc** page and see it appear:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/371ee1910443.png)](/wp-content/uploads/2022/12/image-167.png)

Once Azure Bastion is fully deployed, return to your **SmartHotelHost** virtual machine, then initiate an RDP connection through **Azure Bastion**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/cea376b6bd19.png)](/wp-content/uploads/2022/12/image-141.png)

Enter the identifiers used in the template, then click on **Connect**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8046e86fd64d.png)](/wp-content/uploads/2022/12/image-142.png)

The Azure Bastion RDP session then opens in a new tab in your web browser:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a1cfdc0f93ab.png)](/wp-content/uploads/2022/12/image-143.png)

Return to the Azure Arc service from your Azure portal, then click **Add** in the Servers section:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/2044d688762e.png)](/wp-content/uploads/2022/12/image-144.png)

There are several ways to integrate with Azure Arc. The choice of method will mainly depend on the volume of integration to be carried out. We will test several of them to give you a better idea.

### Step III – Testing a simple server addition:

This method corresponds to adding a **single** server on Azure Arc. This first script performs the following operations:

- Retrieving the agent from the Microsoft Download Center
- Installation of the agent on the server
- Creation of the server resource compatible with Azure Arc

To use this script, click like this:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/9af00b01c8ab.png)](/wp-content/uploads/2022/12/image-145.png)

Azure begins by introducing you to the prerequisites necessary to ensure communication between the server and Azure Arc.

Communication is based on port 443 (**HTTPS**), this requires opening a firewall for outgoing flows, and possibly supporting a proxy service if necessary:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a2ff00808454.png)](/wp-content/uploads/2022/12/image-146.png)

*No network blocking is present in our test environment.*

Click **Next** and fill in the fields:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/3f0f230cc659.png)](/wp-content/uploads/2022/12/image-147.png)

Fill in the appropriate labels if necessary, then click on **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/5778a3e84a7d.png)](/wp-content/uploads/2022/12/image-148.png)

Copy the following script to your **clipboard**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/5b451312a44b.png)](/wp-content/uploads/2022/12/image-149.png)

Return to the RDP session opened using Azure Bastion, then open the **Hyper-V** console:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/d4ffea1a946c.png)](/wp-content/uploads/2022/12/image-150.png)

Log in to the Windows machine **smarthotelweb1**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/59b8af8c5fce.png)](/wp-content/uploads/2022/12/image-151.png)

Enter the Windows session password: **demo!pass123**

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/c57d986ab06e.png)](/wp-content/uploads/2022/12/image-152.png)

In this new session, open the **PowerShell** console:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/aecba866e9b9.png)](/wp-content/uploads/2022/12/image-155.png)

Paste the script given by Azure Arc and press **Enter** to start its execution:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8caeaafa0cdc.png)](/wp-content/uploads/2022/12/image-214.png)

As expected, the script downloads and installs the agent:

![](images/d4f9d7f2570b.png)

Sign in with the correct **Azure AD** account to continue the onboarding process:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/c8561dc8923d.png)](/wp-content/uploads/2022/12/image-158.png)

Validate the authentication process with a **MFA** challenge if necessary:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a469c5cd5d2b.png)](/wp-content/uploads/2022/12/image-159.png)

Close the Internet Explorer window:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/b86137f51227.png)](/wp-content/uploads/2022/12/image-160.png)

The script confirms the successful creation of the server object in Azure Arc:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/c16cfc1232db.png)](/wp-content/uploads/2022/12/image-161.png)

Return to the Azure Arc servers page, refresh the page if necessary:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/9de5c9879286.png)](/wp-content/uploads/2022/12/image-162.png)
### Step IV – Testing an addition of several servers:

To add multiple servers at once on Azure Arc, we can use the second option.This generates an easily transportable script since it manages Azure authentication via the use of the service principal created previously. This script does the following:

- Retrieving the agent from the Microsoft Download Center
- Installation of the agent on the server
- Creation of the server resource on Azure Arc

To continue, click like this:

![](images/e27868e8a93c.png)

Complete the fields and service principal, then click **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/f35e6ad73e5a.png)](/wp-content/uploads/2022/12/image-168.png)

Fill in the appropriate labels if necessary, then click **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/f06a9f603eda.png)](/wp-content/uploads/2022/12/image-169.png)

Copy the script to the clipboard:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/cf00a7308de8.png)](/wp-content/uploads/2022/12/image-171.png)

Return to the Azure Bastion session. On the **Hyper-V** console, connect to the **smarthotelweb2** machine:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1fcb6c6fcc9a.png)](/wp-content/uploads/2022/12/image-173.png)

Enter the same password: **demo!pass123**

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/890548a09e25.png)](/wp-content/uploads/2022/12/image-172.png)

Open the **PowerShell** console:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/87b980b3a33e.png)](/wp-content/uploads/2022/12/image-174.png)

Paste your script, taking care to replace the secret of the service principal with the one given during its creation:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1437890c781e.png)](/wp-content/uploads/2022/12/image-175.png)

Wait for integration processing to complete:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/eaaf0cd1b48e.png)](/wp-content/uploads/2022/12/image-176.png)

Return to the Azure Arc servers page, refresh the page if necessary:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/65c278db7dc2.png)](/wp-content/uploads/2022/12/image-177.png)

No need to provide manual Azure authentication, so this script is intended to be used to mass import servers to Azure Arc.

### Step V – Testing adding a Linux server

Azure Arc also supports servers running Linux distributions through the use of another specific script. It performs the following actions:

- Retrieving the installation script from the Microsoft Download Center
- Configuring the package manager to trust the repository
- Downloading the agent from Microsoft's Linux software repository
- Installing the agent on the server
- Creation of the server resource on Azure Arc

To continue, click on the second option again:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/71445f30a428.png)](/wp-content/uploads/2022/12/image-178.png)

Fill in the fields and service principal again, then click **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a9f97781a160.png)](/wp-content/uploads/2022/12/image-179.png)

Fill in the appropriate labels if necessary, then click **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/361f9147af9b.png)](/wp-content/uploads/2022/12/image-180.png)

Copy the script to the clipboard:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/f5fecfe3a9b1.png)](/wp-content/uploads/2022/12/image-182.png)

Return to the Azure Bastion session. From the Hyper-V server, directly open a PowerShell console and connect to the **UbuntuWAF** machine via SSH:

Enter the password: **demo!pass123**

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1e1539158630.png)](/wp-content/uploads/2022/12/image-183.png)

Paste the script given by Azure Arc, taking care to modify the secret, then press **Enter** to start its execution:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/c37e9fbbb6db.png)](/wp-content/uploads/2022/12/image-216.png)

Let the machine restart if necessary:

![](images/e9d26245e897.png)

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/352812ebc9b6.png)](/wp-content/uploads/2022/12/image-186.png)

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/0993bf5a3aad.png)](/wp-content/uploads/2022/12/image-203.png)

Once the script is successfully completed, check the Azure Arc service for the appearance of the Linux server:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/80badc359e8a.png)](/wp-content/uploads/2022/12/image-204.png)
### Step VI – Test adding an SQL server

A virtual machine hosting a SQL server is also Azure Arc compatible and allows you to manage it in your inventory. The process still relies on launching a script. The latter performs the following actions:

- Checking the connectivity of your environment to Azure and the specified machine
- Integration of the host machine via the Azure Connected Machine agent if absent
- Initiation of discovery of SQL Server instances
- Adding your target machine's SQL Server instances to Azure Arc

Click like this:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/b9d0638ef722.png)](/wp-content/uploads/2022/12/image-187.png)

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/489f6a02934b.png)](/wp-content/uploads/2022/12/image-188.png)

Complete the fields, then click **Next**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/62bdece266f5.png)](/wp-content/uploads/2022/12/image-189.png)

Copy the script to the clipboard:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/b80c3d973c21.png)](/wp-content/uploads/2022/12/image-191.png)

Return to the Azure Bastion session, on the **Hyper-V** console, open a connection to the **smarthotelSQL1** server:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/d94397dbf66a.png)](/wp-content/uploads/2022/12/image-192.png)

Enter the password: **demo!pass123**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/dbe063892aa6.png)](/wp-content/uploads/2022/12/image-193.png)

Disable Internet Explorer protection:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/24d41cea2600.png)](/wp-content/uploads/2022/12/image-196.png)

Download Microsoft Edge by [this link](https://www.microsoft.com/en-us/edge/server/download):

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/b839c1640eea.png)](/wp-content/uploads/2022/12/image-197.png)

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/6af4d6a2ef26.png)](/wp-content/uploads/2022/12/image-198.png)

Validate Edge pop-ups:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8312d89cad09.png)](/wp-content/uploads/2022/12/image-199.png)

Open the **PowerShell** console:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/4aef10cb669b.png)](/wp-content/uploads/2022/12/image-194.png)

Paste the script previously given by Azure Arc and validate with the **Enter** key:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8fdd9ae8410c.png)](/wp-content/uploads/2022/12/image-195.png)Authenticate with your Azure account. If no window opens, enter the URL into your web browser and authenticate with your Azure account:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1e524ec67483.png)](/wp-content/uploads/2022/12/image-200.png)

Click **Continue**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/458469b00f75.png)](/wp-content/uploads/2022/12/image-201.png)

Wait for the script to complete the SQL Server integration on Azure Arc:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/ed70fafd4ff3.png)](/wp-content/uploads/2022/12/image-202.png)

Once finished, find the SQL server in the list of Azure Arc servers:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/b86d79df2742.png)](/wp-content/uploads/2022/12/image-205.png)

The WindowsAgent.SqlServer agent is present in the server extensions:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/3eadd1711c6f.png)](/wp-content/uploads/2022/12/image-237-1024x437.png)

Also find the SQL server in the Azure Arc list below:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/687ac4ce4e37.png)](/wp-content/uploads/2022/12/image-226.png)

Like an Azure SQL Server, this integration on Azure Arc provides database visibility or provides integration with Microsoft Defender for SQL:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a3658558ebc4.png)](/wp-content/uploads/2022/12/image-227.png)
### Step VII – Azure Arc Feature Testing

A large number of features are available to help manage integrated servers on Azure Arc. I have selected a few for you:

### Windows Admin Center

Inaugurated in 2018, **Windows Admin Center** is a web interface intended for configuring servers, as **Server Manager** would already do, but remotely.

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/ea9892d31757.png)](/wp-content/uploads/2022/12/image-217.png)

Here is a Microsoft poster summarizing the features of **Windows Admin Center**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/9683b640d58c.png)](/wp-content/uploads/2022/12/image-224.png)

It is also possible to download **Windows Admin Center** on any Windows 10 (version 1709 or later), or Windows Server (version 2016 or later) machine:

In our example, the installation of **Windows Admin Center** is necessary before you can use it:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/ded9ba264dda.png)](/wp-content/uploads/2022/12/image-207.png)

Start the **installation** of **Windows Admin Center**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/5d8982711356.png)](/wp-content/uploads/2022/12/image-208.png)

Wait several minutes:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1809fb82af56.png)](/wp-content/uploads/2022/12/image-209.png)

Once completed, the following notification will appear:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/8fc7efc97a99.png)](/wp-content/uploads/2022/12/image-210.png)

Return to the Azure Arc resources group to add an additional RBAC role to your Azure AD identity:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/45e5e6173c04.png)](/wp-content/uploads/2022/12/image-211.png)

Add the role like this:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/4b05904e14b9.png)](/wp-content/uploads/2022/12/image-218.png)

Return to **Windows Admin Center** and see that the notification disappears, then log in:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/d20ac3cbbff6.png)](/wp-content/uploads/2022/12/image-220.png)

*Wait several minutes if necessary.*

Find the **Windows Admin Center** console and all its features, such as:

- Access to the Windows registry
- Network and firewall configuration
- Access to Windows event logs
- File Explorer

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/9433e3bc6130.png)](/wp-content/uploads/2022/12/image-221.png)

It is even possible to open an RDP session from **Windows Admin Center** ????

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/7f567c00fab8.png)](/wp-content/uploads/2022/12/image-222.png)

Enter the session password: **demo!pass123**

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/09c6d4704289.png)](/wp-content/uploads/2022/12/image-223.png)
### Defender for Cloud

> Microsoft Defender for Servers provides threat detection and advanced defenses to your Windows and Linux machines, whether they run in Azure, AWS, GCP, or on-premises. Microsoft Defender for Servers is available in two plans:[Microsoft Doc](https://docs.microsoft.com/fr-fr/azure/defender-for-cloud/defender-for-servers-introduction)

In other words, integrating a resource into Microsoft Defender activates a large number of security measures (flaw sensors, vulnerability assessment, threat intelligence, etc.), but also provides the possibility of managing alerts and incidents from the Microsoft security center.

[Two plans are](https://docs.microsoft.com/fr-fr/azure/defender-for-cloud/defender-for-servers-introduction#what-are-the-microsoft-defender-for-server-plans)[available](https://docs.microsoft.com/fr-fr/azure/defender-for-cloud/defender-for-servers-introduction#what-are-the-microsoft-defender-for-server-plans) depending on the server concerned and the features sought. Plan 2 corresponds to the old plan called Defender for Server:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/76cc7c01cd0a.png)](https://jlou.eu/wp-content/uploads/2022/06/image-13.png)

The list of Defender for Server benefits can be found [here](https://docs.microsoft.com/fr-fr/azure/defender-for-cloud/defender-for-servers-introduction#what-are-the-benefits-of-defender-for-servers).

Activating Defender for Server is easy, click on one of the Azure Arc servers, then go to the **Security** section and finally click like this:

![](images/355dd9b27676.png)

Click the subscription hosting your Azure Arc resources:

![](images/3b32e1e77b2a.png)

Enable the plan for Defender for Servers:

![](images/f4a2b47b7f2f.png)

Whether the server is under Linux or Windows, the agent installation is carried out in the same way as for Azure resources:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/12058643087b.png)](/wp-content/uploads/2022/12/image-238.png)
### Azure Policy Guest configuration

Similar to Azure resources, **Azure Policy** supports auditing the health of your Azure Arc-enabled server through guest configuration policies. Azure Policy guest configuration definitions can audit or enforce settings inside the machine.

Please note that this service is chargeable for non-Azure resources:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/ecb380d51a4e.png)](/wp-content/uploads/2022/12/image-231.png)Unlike **Defender for Cloud** where activation is possible from an Azure subscription for all resources of the same type, activation of this functionality must be carried out on each Azure Arc server:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/530bd02bcadb.png)](/wp-content/uploads/2022/12/image-232.png)

Check the desired boxes:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/0ac2cca17f6e.png)](/wp-content/uploads/2022/12/image-233.png)

The new fonts are clearly visible, but awaiting launch:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1f597f7ae1b7.png)](/wp-content/uploads/2022/12/image-234.png)

Return to the Hyper-V to shut down the virtual machine:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/ca97ade5bf94.png)](/wp-content/uploads/2022/12/image-236.png)

Once stopped, restart there:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/efb41add820e.png)](/wp-content/uploads/2022/12/image-235.png)

Wait a good quarter of an hour to hope to see results on the fonts:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/1fe2ac60ce3b.png)](/wp-content/uploads/2022/12/image-239.png)
### Monitoring

As with Azure resources, log backup is also available. Activation of Defender for Server Plan 2 automates its implementation and includes 500 MB per day for logs in the cost:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/011191970af8.png)](/wp-content/uploads/2022/12/image-240.png)
### Insights

Enabling additional monitoring capabilities provides insights into the performance and dependencies of your Arc resources.

Click here to configure the settings:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/a7b6925cb80c.png)](https://jlou.eu/?attachment_id=3495)

**Activate** the service:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/e7e6d0334eca.png)](/wp-content/uploads/2022/12/image-245.png)

A **Log Analytics Workspace** is required. Choose an existing one or create a new one:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/2522c5058c39.png)](/wp-content/uploads/2022/12/image-246.png)

When you hear the full deployment, check the list of extensions to see **AMA**:

[![](https://jlou.eu/ne-bougez-pas-azure-arc-vient-a-vous/images/2df9acd0cdda.png)](/wp-content/uploads/2022/12/image-244.png)

*AzureMonitorWindowsAgent for Windows  
AzureMonitorLinuxAgent for Linux*

You have to wait a bit to get the data and draw interesting analyzes from it.

![](images/7b9392d3558c.png)

There is still a lot to say about other features, such as [Machine Configuration](https://learn.microsoft.com/fr-fr/azure/governance/machine-configuration/overview) or [Update Management Center](https://learn.microsoft.com/fr-fr/azure/update-center/overview), …

###  Conclusion

Microsoft demonstrates openness to other environments via Azure Arc. Centralizing operations on the Azure portal without taking into account the origin of the IT resource is a great step forward because it facilitates infrastructure management. This also allows you to always benefit from the latest services added by Microsoft.