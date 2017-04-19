Commands must be run in the `/groot/` folder
## Building
`sudo docker-compose up -d --build`

## Viewing Logs
`sudo docker-compose logs -f`

## Create a new client key
`sudo docker-compose run groot-api-gateway ./build/groot-api-gateway -r <client_name>`

## Check a client key
`sudo docker-compose run groot-api-gateway ./build/groot-api-gateway -c <client_key>`


