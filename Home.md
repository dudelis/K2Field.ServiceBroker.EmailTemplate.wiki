# User Manual

## Installation of the ServiceBroker
In order to install the ServiceBroker and all other artifacts, you need to run the Install.ps1 file in the Release package, which will do the following:
- copy the ServiceBroker binaries (**K2Field.ServiceBroker.EmailTemplate.dll**) to the ..\K2 Blackpearl\ServiceBroker\ folder;
- register the Service Type with the name **'K2Field_ServiceBroker_EmailTemplate'**;
- deploys the Test package, which contains the following artifacts:
   - ServiceInstance;
   - SmartObjects, some of which already contain data for testing;
   - Examples of Views and Forms, which can be used to configure EmailTemplates and Placeholders;
   - Workflow, which sends Email to the Originator with a predefined template.

## Service Authentication
Since the main idea of the Service Broker is to run the ADO.NET queries dynamically, the following Authentication Modes may be used with the Service Type:
- Impersonate;
- ServiceAccount;
But you need to take into account, that all the SmartObjects, which will be subsequently called from dynamic ADO.NET queries, will use the authentication of their Service Instances. Moreover, the Smartobject, generated from this service instance will be called within the workflow, i.e. by the K2 Service Account.

## Configuration of the Service Instance
After you ran the installer, you will have a pre-configured Service Instance, installed on your K2 Server. But you can configure the Service Instance manually. Below you can see the description of the Service Instance Configuration parameters:
- **SMO System Name** - this is the system name of the SmartObject, which will contain your dynamic placeholders and the associated ADO.NET queries. In the test package this System SMO is called _K2Field_EmailTemplate_SMO_Placeholders_. For a detailed explanation of the Schema for such SMO, please, see the section below;
- **SMO List Method Name** - this a system name of the List Method to extract all the Dynamic placeholders from the SMO, mentioned above (e.g. _GetList_);
- **SMO Placeholder Property Name** - name of the property from the above-mentioned SMO, where the placeholder names are stored (e.g. _Placeholder_);
- **AdoNetPropertyName** - name of the property from the above-mentioned SMO, where ADO.NET queries are stored (e.g. _AdoNetQuery_);
- **SMO Return Property** - name of the property from the above-mentioned SMO, which contains the name of the property to be returned from ADO.NET query to replace the placeholder in the Email Template (e.g. _ReturnProperty_)
- **Placeholder Wrapper Symbol** - the symbol(s), which will be used by the ServiceBroker to search and replace the placeholders in the ADO.NET queries and Email Templates (e.g. _$_. Email Subject: Dear $DestinationDisplayName$...);
- **ADO.NET query placeholders, delimited with (;)** - a delimited string of placeholders, which can be used in the ADO.NET queries as input parameters (e.g. _pDestination;pProcInstId_ - SELECT [DisplayName] FROM URMService_User WHERE [FQN] = $pDestination$)
- **Static Placeholders, delimited with (;)** - the names of the placeholders, which will not be associated with any ADO.NET queries, but will use the data, supplied from the Workflow. This can be such information as Worklist Item URL or name of some Worklfow Datafields (e.g. _WorkflowName;ActivityName;MainPageUrl_)

## Static Parameters Explained

## Dynamic Parameters Explained

## Limitations

There are several limitations in the ServiceBroker, which are listed below:
- it is not always possible to query Reporting SMOs. Due to asynchronous nature of the K2 reporting, the queried data might not be yet available when the call is made;