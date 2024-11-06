> This is the guide one how to configure Abflags v1 self-hosted.

## Require configure

### Database

In order for the Abflags server to operate, you need a running database and details to connect to it.

The available options are listed in the table below. We use [typeorm](http://typeorm.io/) to connect to your database.

<table>
  <tr>
    <th>Environment variable</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>MYSQL_HOST</td>
    <td>127.0.0.1</td>
    <td>The database host</td>
  </tr>
  <tr>
    <td>MYSQL_PORT</td>
    <td>3306</td>
    <td>The database port</td>
  </tr>
  <tr>
    <td>MYSQL_USER</td>
    <td>abflags</td>
    <td>The database username</td>
  </tr>
  <tr>
    <td>MYSQL_PASS</td>
    <td>abflags</td>
    <td>The database password</td>
  </tr>
  <tr>
    <td>MYSQL_DB</td>
    <td>abflags</td>
    <td>The name of the database</td>
  </tr>
</table>

After this, we will provide detailed instructions on how to create users and databases, and how to grant user permissions to run Abflags.
- Create user:

```sql
create user 'abflags'@'%' identified by '<password>';
```
- Grant permissions:
```sql
GRANT SELECT, UPDATE, INSERT, DELETE, INSERT, DROP, TRIGGER, CREATE, ALTER, INDEX ON abflags.* TO 'abflags'@'%';
```

### Redis

`REDIS_URI`: uri for cache api, ex: redis://127.0.0.1:6379

`REDIS_HOST`: the redis host

`REDIS_PORT`: the redis port

