Credit: [Sensu installation Page](https://docs.sensu.io/sensu-go/latest/operations/deploy-sensu/install-sensu/)  
Working with firewalls: [Firewalls](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-using-firewalld-on-centos-7)

**Sensu Backend Install For Centos:**

1. _Add the Sensu repository_
* curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash

2. _Install the sensu-go-backend package_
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
* sensu-backend init

7. _Web Client_
* After starting the Sensu backend, open the web UI by visiting http://localhost:3000.
* You may need to replace localhost with the hostname or IP address where the Sensu backend is running.
* Log in using your Sensu Creds
* If you are using Docker and did not change adm creds you can use username admin and password P@ssw0rd!.
* Otherwise your creds are the ones you set in step 6

8. _Make sure the backend is running_
* curl http://127.0.0.1:8080/health
* Should output "Healthy": true

**Installing Sensuctl If you would rather a command-line:**

1. _sensuctl_
* command-line tool for managing resources within Sensu.
* It calls Sensu’s HTTP API to create, read, update, and delete resources, events, and entities.

2. _Add the Sensu repository_
* curl https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash

3. _Install the sensu-go-cli package_
* sudo yum install sensu-go-cli

4. _To start using sensuctl, run sensuctl configure and log in with your user credentials, namespace, and Sensu backend URL._
 * _Use the following code to configure sensuctl with default values_
* sensuctl configure -n \
* --username 'YOUR_USERNAME' \
* --password 'YOUR_PASSWORD' \
* --namespace default \
* --url 'http://127.0.0.1:8080'
* _The -n flag triggers non-interactive mode_
* _Run sensuctl config view to see your user profile_

5. Change the default admin password
* sensuctl user change-password --interactive

**Installing and Setting up Sensu Agents**
* _Agents are supported on Ubuntu/Debian, RHEL/CentOS, Windows, and Docker._

1. Add the Sensu repository
* curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash

2. _Install the sensu-go-agent package_
* sudo yum install sensu-go-agent

3. _Configure Sensu Agent and Start it_
* _Configure with_ sensu-agent start or an /etc/sensu/agent.yml file
* _You have to use the_ --backend-url _flag_

4. _Copy the config template from the docs_
*  sudo curl -L https://docs.sensu.io/sensu-go/latest/files/agent.yml -o /etc/sensu/agent.yml

5. _Start sensu-agent using a service manager_
* service sensu-agent start
* for a complete configuration and list of flags go [here](https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/agent/#configuration-via-flags)

6. _Keepalive Events_
* _To confirm that the agent is registered with Sensu and is sending keepalive events, open the entity page in the web ui or run_ sensuctl entity list

7._ To run an example event run the following in the events API:_  
curl -X POST \  
-H 'Content-Type: application/json' \  
-d '{  
  "check": {  
    "metadata": {  
      "name": "check-mysql-status"  
    },  
    "status": 1,  
    "output": "could not connect to mysql"  
  }  
}' \  
http://127.0.0.1:3031/events
* _To make an ok event change the_ status _to_ 0_, or change the_ output _to_ connected to mysql _for a different event_