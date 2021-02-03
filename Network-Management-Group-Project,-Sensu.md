[Sensu installation Page](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/)

For Centos:

1. _Add the Sensu repository_
* curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash

2._ Install the sensu-go-backend package_
* sudo yum install sensu-go-backend

3. _Copy the config template from the docs_
* sudo curl -L https://docs.sensu.io/sensu-go/latest/files/backend.yml -o /etc/sensu/backend.yml

4. _Start sensu-backend using a service manager_
* sudo service sensu-backend start

5. _Verify that the backend is running_
* service sensu-backend status

6. _Set up your username and password_
* export SENSU_BACKEND_CLUSTER_ADMIN_USERNAME=YOUR_USERNAME
* export SENSU_BACKEND_CLUSTER_ADMIN_PASSWORD=YOUR_PASSWORD
sensu-backend init