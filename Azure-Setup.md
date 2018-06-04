Open `setup.ini` in a text editor.

## Note, the links below reference portal.azure.com.  To use the US Government portal, you need to use portal.azure.us.

* Populate the following values in the Azure section.
     - `EnviornmentName` either **AzureCloud** or **Azureusgovernment**
     - `AzureBaseAddress` e.g. **azurewebsites.net** or **azurewebsites.us**
     - `ResourceGroupLocation` e.g. **East US** or **US Gov Virginia**
     - `ResourceGroupName` e.g. **AcmeComparion**

* Go to [Active Directory](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Properties) and copy the value from `Directory ID` and put it in `TenantID`
* Go to [Subscriptions](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade) and copy the value from `SUBSCRIPTION ID` of your subscription and put it in `SubscriptionID`

* In Azure Portal, Go to [Active Directory | App Registrations](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)
     - Click **New Application Registration**
     - Give it a name, eg. **MyApp**
     - Select **Web App/API**
     - For URL, enter something like https://foo.expertchoice.com.  
     - Click **Create**
     - Click **Settings**
     - Click **Keys**
     - Enter a name for the key under **Description**, e.g. **MyApp**
     - Select a time period under **Duration**
     - Click **Save**
     - Copy the text under **Value** and put it in `ServicePrincipalKey`

* Go to [Subscriptions](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade) and then select your subscription.
* Select **Access control (IAM)**
* Select **Add**.  In the dropdown, select **Owner** and in the **Select** textbox, enter the name you used before, e.g. **MyApp**.  Click the Application that appears below then click **Save**. 
