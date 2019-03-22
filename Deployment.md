Developing/running/testing the whole system can be done the easiest by using the command and manifest below:
# Docker stack manifest
```yml
version: '3.4'
services:
  db:
    image: mongo:4
    volumes:
    - /etc/localtime:/etc/localtime:ro
  mq:
    image: rabbitmq:3
    volumes:
    - /etc/localtime:/etc/localtime:ro    
    networks:
    - mq
    - default
    environment:
      HOSTNAME: mq
  api:  
    image: record-import-api
    image: quay.io/natlibfi/melinda-record-import-api
    depends_on:
    - db
    volumes:
    - /etc/localtime:/etc/localtime:ro
    environment:            
      API_URL: ${API_URL}
      MONGODB_URI: mongodb://db/db
      CROWD_URL: ${CROWD_URL}
      CROWD_APP_NAME: ${CROWD_APP_NAME}
      CROWD_APP_PASSWORD: ${CROWD_APP_PASSWORD}    
      DEBUG: 1
    ports:
    - "8080:8080"
  controller:
    image: record-import-controller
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
      API_USERNAME: ${API_USERNAME}
      API_PASSWORD: ${API_PASSWORD}
      AMQP_URL: amqp://mq
      MONGODB_URI: mongodb://db/db 
      BLOB_METADATA_TTL: '1 hour'
      BLOB_CONTENT_TTL: '15 minutes'
      CONTAINER_NETWORKS: "[\"record-import_mq\"]"
      DEBUG: 1
networks:
  mq:
    driver: overlay
    attachable: true
```
# Environment variables
|Name|Description|
|---|---|
|**API_URL**|This is the URL that is prefixed to paths returned by the API. Defaults to *http\://localhost:8080*. Set it to *http\://\<your-public-ip\>:8080* when running in Docker|
|**CROWD_URL**|URL of the Crowd API service|
|**CROWD_APP_NAME**|Crowd application name|
|**CROWD_APP_PASSWORD**|Crowd application password|
# Deploy the stack
```sh
docker stack deploy -c record-import.yml record-import
```
## Setting environment variables
Set these on the command line:
```sh
API_URL=http://foo:8080 CROWD_URL=http://bar CROWD_APP_NAME=foo CROWD_APP_PASSWORD=bar docker stack deploy -c record-import.yml record-import
```
Or from and env file:
```sh
set -a;source .env;set +a;docker stack deploy -c record-import.yml record-import
```
