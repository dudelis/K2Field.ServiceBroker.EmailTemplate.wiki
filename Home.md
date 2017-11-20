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

## Configuration of the Service Instance

## Static Parameters Explained

## Dynamic Parameters Explained

## Limitations

There are several limitations in the ServiceBroker, which are listed below:
- it is not always possible to query Reporting SMOs. Due to asynchronous nature of the K2 reporting, the queried data might not be yet available when the call is made;