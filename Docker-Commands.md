Commands must be run in the `/groot/` folder
## Building
`sudo docker-compose up -d --build`

To only rebuild/redeploy one container:
```
sudo docker-compose stop <groot-service>
sudo docker-compose build <groot-service>
sudo docker-compose up -d --no-deps <groot-service>
```

or, alternatively:
```
sudo docker-compose up -d --no-deps --build <groot-service>
sudo docker-compose -f docker-compose-prod.yml up -d --no-deps --build <groot-service>
```


### In Production

Note that to use the production `docker-compose` manifest, you need to add `-f docker-compose-prod.yml` to your commands. (i.e. `sudo docker-compose -f docker-compose-prod.yml up -d --no-deps groot-api-gateway`)

## Viewing Logs
`sudo docker-compose logs -f`

## Create a new client key
`sudo docker-compose run groot-api-gateway ./build/groot-api-gateway -r <client_name>`

## Check a client key
`sudo docker-compose run groot-api-gateway ./build/groot-api-gateway -c <client_key>`


