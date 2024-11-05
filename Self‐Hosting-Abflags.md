# Getting Started

This section applies only if you plan to self-host Abflags. If you are looking for a solution from us, you should head over to [abflags.wolfx.app](https://abflags.wolfx.app)

## Requirements

You will need:
- Node.js v18.0+
- MariaDB v11.0+
- Create an ablfags user and database

## Start Abflags Server

Whichever option you choose to start Abflags, you need to add the following details to your Mysql database:

```
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=abflags
MYSQL_PASS=
MYSQL_DB=abflags
```

---

Once the server has started, you will see the message:
> Starting Abflags using Nestjs 10.0.0 on port: 3232

**Modify your environment variables as follows:**
```
...
PORT=
CONTEXT_PATH=<The root path of the application>

API_ROOT_URL=<root path for file upload>
...

# not support redis cluster
REDIS_URI=<redis uri>
REDIS_HOST=<redis ip>
REDIS_PORT=<redis port>

...
FRONT_BASE_URL=<frontend domain or ip for cors origin>
...
```

## Create an api token for your client

- [API Token creation](/wiki/guides/api-token-creation)

## Test your server and create a sample API call

After starting both the backend and frontend Abflags, please access [localhost:4200](http://localhost:4200/) in your browser. If you see no feature flags, please try creating one using curl like so:
```curl

```
