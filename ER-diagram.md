# public sceham, postgres db

![relationships real large](https://github.com/tabi-memo/backend/assets/59109232/4979554c-3b6b-4f9b-9b5d-7bf531f5b7e5)




```sh
#!/usr/bin/env bash

user="postgres"
password="postgres"
host="localhost"
port='54322'
database='postgres'

docker container run \
    --rm \
    --net="host" \
    -v "${PWD}/output:/output" \
    schemaspy/schemaspy:latest \
        -t pgsql11 \
        -host ${host} \
        -port ${port} \
        -db ${database} \
        -u ${user} \
        -p ${password} \
        -s public
```

# auth sceham, postgres db


![relationships real compact](https://github.com/tabi-memo/backend/assets/59109232/4b530fcf-77b7-41a7-9c82-8652d9d34f0a)

```sh
#!/usr/bin/env bash

user="postgres"
password="postgres"
host="localhost"
port='54322'
database='postgres'

docker container run \
    --rm \
    --net="host" \
    -v "${PWD}/output:/output" \
    schemaspy/schemaspy:latest \
        -t pgsql11 \
        -host ${host} \
        -port ${port} \
        -db ${database} \
        -u ${user} \
        -p ${password} \
        -s auth
```


