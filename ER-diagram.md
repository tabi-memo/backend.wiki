# public sceham, postgres db

<img width="813" alt="Screenshot 2023-12-21 at 4 26 49 PM" src="https://github.com/tabi-memo/backend/assets/59109232/31225353-dc7a-4802-9b73-ea3595044a67">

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

# public sceham, postgres db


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


