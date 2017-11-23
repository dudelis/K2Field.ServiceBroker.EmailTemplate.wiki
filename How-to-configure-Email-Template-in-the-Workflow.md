In order to configure an Email Template inside the workflow, I recommend to follow the below-mentioned approach so that to avoid lots of manual work:
1. Add an event where you need to use the Email template (Email Notification, Client Event, Escalation with Email etc.). In the subject definition screen, drag and drop the Expression function from the function browser:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing1.png)
2. Give a descriptive name to the expression and check the checkbox to save the expression configuration. Drag and drop the property OutputEmailSubject from the GetEmailTemplate method:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing2.png)
3. Map the input parameters to the values from the workflow (1) and InputEmailSubject (or InputEmailBody if you are configuring the Email Body) to the output of the second SMO, which stores the Email Templates (2):
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing3.png)
4. If you use the Email Template SmartObject from the installed package, please, configure the following mappings as input parameters (AdditionalFilter can be also mapped here if you use it):
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing4.png)
5. Apply all the changes and move to the configuration of the Email Body of the current Event. All you need to do is to drag and drop the saved expression to the Email Body canvas:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing5.png)
then remove the mapping for the InputEmailSubject and configure the mapping for the InputEmailBody:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing6.png)
and then change the Return property of the GetEmailTemplate method:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/WorkflowEditing7.png)

I also recommend to save the configuration of the expression for the Email Body. Thus you can reuse them in other places, where Email Templates are needed. But, please, take into account the following:
- you may encounter the workflow error when the mapped property context does not exist. E.g. you reused the expression, in which you used a Worklist Item link as one of the input parameters but the Activity does not have any client events.
- if you use AdditionalFilter property, you will have to change them in all the expressions.

If any questions, please, log an issue!
