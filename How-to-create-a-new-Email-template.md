If you installed the ServiceBroker from the Installation script, you will also have the following K2 artifacts created:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/Artifacts.PNG)

If you want to create a new template or a new placeholder, you need to open the form **K2Field.EmailTemplate.Form.Main**.
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/MainPage.PNG)

In the upper section, please, click **Add** button, if you want to add, or **Edit** button, if you want to edit the Email Template. You will see the following subform opened:
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/EmailTemplateEdit.PNG)

When creating this framework, I made an assumption, that usually only 1 email is sent per activity. Sometimes there can be more, when you have additional escalations etc. That is why the structure of the Email Template SMO is the following:

- **Workflow Name** - select the workflow, where the template is used. You will be able to select the Workflow only if you have K2 Administrator permissions and the workflow has been previously deployed to K2 Server;
- **Activity** - select the activity of the above-selected workflow, where the email template is used;
- **Additional Filter** - this field can be used to filter out the template you need by adding your custom parameters, e.g. EscalationLevel1 or EN/DE/RU etc. You can define it on your own and then use the parameters in the workflow.
- **Email Subject** - enter the email subject of the template;
- **Email Body** - enter the email body of the template. It can be a rich text. **But be careful, when using rich text formatting. You have to be careful so that not to insert any html tag inside the placeholder (e.g. _<strong>$requestId</strong>$_). The Service Broker will not be able to identify the placeholder and that is why it will not be replaced with a runtime value.**
- **Placeholders** - you can see a list of all placeholders, which are used by the configured Service Instance (Static and Dynamic ones). When creating an Email Subject or Email Body template, you can even drag and drop the placeholder into the textbox OR rich textbox.
![](https://github.com/dudelis/K2Field.ServiceBroker.EmailTemplate/blob/master/WikiImages/EmailTemplateEdit1.png)
