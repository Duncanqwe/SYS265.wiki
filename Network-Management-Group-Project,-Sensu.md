[Sensu installation Page](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/)

For Centos:

1. Add the Sensu repository
* curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash

2. Install the sensu-go-backend package
* sudo yum install sensu-go-backend

3. Copy the config template from the docs
* sudo curl -L https://docs.sensu.io/sensu-go/latest/files/backend.yml -o /etc/sensu/backend.yml

4. Start sensu-backend using a service manager
* sudo service sensu-backend start

5. Verify that the backend is running
* service sensu-backend status