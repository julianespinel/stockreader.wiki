# Release changes to production

To release changes made in the Stockreader (api service in docker-compose.yml):

1. Verify what docker-machine environment are you using: `docker-machine active`
2. If you want to change the environment: `eval $(docker-machine env stockreader)`

Next, type the following commands in a terminal: 

1. Rebuild the service: `docker-compose build api`
1. Restart the service: `docker-compose up --no-deps -d api`