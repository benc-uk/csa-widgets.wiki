# Welcome to the HP Cloud Service Automation Custom Widgets Wiki.

## Installation steps
Go to CSA admin console and click into the 'Organisations' tile. Select the organisation you want to add the widget to, and click; Dashboard Widgets -> Add Mashup. See below:
![add_mashup](https://cloud.githubusercontent.com/assets/14251830/10383737/0d451d1c-6e33-11e5-9d88-b3396f368977.png)

Open the HTML file for the widget you want in a text editor, copy and paste the content of the html file into the "Add Mashup Widget" dialog box. See below:
![add_mashup2](https://cloud.githubusercontent.com/assets/14251830/10383837/4b9bb444-6e34-11e5-8660-63c41aa3719a.png)

**Note.** You will have to log out and back into the relevant organisation consumer portal for changes to take effect

#### Extra configuration required for the 'Quota' widget:
- Create a folder named **'quotas'** in the following location: *{csa_base_dir}\portal\node_modules\mpp-ui\dist\quotas\* Place the quota text files in this folder. This repo contains some examples inside the [quotas folder](https://github.com/benc-uk/csa-widgets/tree/master/quotas)
 - **quotas\defaults.txt** – CSA system wide quota. Must have at least this file in place
 - **quotas\\{org_name}.txt** – Override quotas for specified CSA organisation. Ignored if file not found
 - **quotas\\{username}.txt** – Override quotas for specified user. Ignored if file not found
- Place the two JavaScript files **jquery.flot.js** and **jquery.flot.pie.js** found in the [scripts folder](https://github.com/benc-uk/csa-widgets/tree/master/scripts) into *{csa_base_dir}\portal\node_modules\mpp-ui\dist\scripts*


#### Extra configuration required for the 'Subscriptions by Day' widget:
- Place the four JavaScript files **jquery.flot.js**, **jquery.flot.categories.js**, **jquery.flot.stack.js** and **jquery.flot.resize.js** found in the [scripts folder](https://github.com/benc-uk/csa-widgets/tree/master/scripts) into *{csa_base_dir}\portal\node_modules\mpp-ui\dist\scripts*


#### Extra configuration required for the 'Current Services' Widget:
- Place the two JavaScript files **jquery.flot.js** and **jquery.flot.pie.js** found in the [scripts folder](https://github.com/benc-uk/csa-widgets/tree/master/scripts) into *{csa_base_dir}\portal\node_modules\mpp-ui\dist\scripts*

#### Extra configuration required for the 'vCenter' Widget:
- Create a folder named **vcenter_widget** in the location: *{csa_base_dir}\portal\node_modules\mpp-ui\dist\* and place the XML file **'vcenter_input.xml'** parsed by the widget in this folder. 
- This widget will also read 'vmwareLogo.jpg' from this same directory
- This repo [contains an example folder](https://github.com/benc-uk/csa-widgets/tree/master/vcenter_widget) containing both files
- It is assumed that some external process or workflow updates the **vcenter_input.xml** file periodically, this is not done by the widget