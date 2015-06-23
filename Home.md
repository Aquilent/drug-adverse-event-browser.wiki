Welcome to the drug-adverse-event-browser wiki!

# How to access the prototype

The prototype is deployed at Amazon Web Services (AWS). It is deployed in 3 different environments. Each environment represents a stage in the development life-cycle. There is also a Continuous Integration (CI) web tool that supports the life-cycle.

* [Integration environment](http://GSA-ADS-2-elbWebEx-1XW3L9AR865WX-1190800821.us-east-1.elb.amazonaws.com/) - Developers deploy new changes here first and test them (in combination with changes of potential other developers)
* [Test environment](http://gsa-ads-2-elbwebex-1xgxl96uoikd2-875896220.us-east-1.elb.amazonaws.com/) - When there is enough critical mass of changes that constitute what the stakeholders consider a new version of the web application, the changes made are deployed here. Testers will use this environment to verify these changes meet the requirements.
* [Production environment](http://gsa-ads-2-elbwebex-78q3jg7hc5tw-392618258.us-east-1.elb.amazonaws.com/) - This is the live environment. Once a the changes deployed in the Test environment pass the test criteria, that version is released (deployed) to this environment.
* [Continuous Integration](http://52.5.87.63/) - This shows the status of deployments to various environments.

_Note: These URLs will changes_
