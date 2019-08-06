Developing/running/testing the whole system can be done the easiest by using the commands and manifest below:
# Docker stack manifest
```yml
version: '3.4'
services:
  db:
    image: mongo:4
    volumes:
    - /etc/localtime:/etc/localtime:ro
    deploy:
      restart_policy:
        condition: any
  mq:
    image: rabbitmq:3
    volumes:
    - /etc/localtime:/etc/localtime:ro    
    networks:
    - mq
    - default
    environment:
      HOSTNAME: mq
    deploy:
      restart_policy:
        condition: any
  api:  
    image: quay.io/natlibfi/melinda-record-import-api
    depends_on:
    - db
    volumes:
    - /etc/localtime:/etc/localtime:ro
    - /${USERS_FILE}:/users.json:ro
    environment:            
      API_URL: ${API_URL}
      MONGO_URI: mongodb://db/db
      PASSPORT_LOCAL_USERS: 'file:///users.json'
      DEBUG: 1
    ports:
    - "8080:8080"
    deploy:
      restart_policy:
        condition: any
  controller:
    image: quay.io/natlibfi/melinda-record-import-controller
    depends_on:
    - api
    - db
    - mq
    volumes:
    - /etc/localtime:/etc/localtime:ro
    - /var/run/docker.sock:/var/run/docker.sock
    environment:            
      API_URL: ${API_URL}
      API_USERNAME: foo
      API_PASSWORD: bar
      AMQP_URL: amqp://mq
      MONGO_URI: mongodb://db/db
      BLOB_METADATA_TTL: '1 hour'
      BLOB_CONTENT_TTL: '15 minutes'
      CONTAINER_NETWORKS: "[\"record-import_mq\"]"
      DEBUG: 1
    deploy:
      restart_policy:
        condition: any
networks:
  mq:
    driver: overlay
    attachable: true
```
# Environment variables
|Name|Description|
|---|---|
|**API_URL**|Defaults to *http\://localhost:8080*. Set it to *http\://\<your-public-ip\>:8080* so that the API can be accessed from the dispatched containers and outside Docker.
|**USERS_FILE**|File containing the user authentication and authorization "database". See below for the format of this file
# Local user configuration
The following shows the format of the user configuration file
```json
[
    {
        "id": "foo",
        "password": "bar",
        "name": {
            "givenName": "foo",
            "familyName": "bar"
        },
        "displayName": "foo",
        "emails": [{"value": "foo@fu.bar", "type": "work"}],
        "organization": [],
        "groups": [
            "admin"
        ]
    }
]
```
# Deploy the stack
```sh
docker stack deploy -c record-import.yml record-import
```
## Setting environment variables
Set these on the command line:
```sh
API_URL=http://<public-ip>:8080 docker stack deploy -c record-import.yml record-import
```
Or from a env file:
```sh
set -a;source .env;set +a;docker stack deploy -c record-import.yml record-import
```
