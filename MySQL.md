# MySQL HowTo

## Run MySQL Server in a Docker Container

```bash
docker run --rm \
   -v/tmp/test1:/var/lib/mysql \
   --name mysql01 \
   -e MYSQL_ROOT_PASSWORD=root \
   -d \
   mysql/mysql-server
```

- the `-v` option ensures that the database is saved on the host.  The default directory where MySQL saves the database is `/var/lib/mysql`. This directory can be configured in `/etc/mysql/my.cnf`, as explained in [this post](https://www.mkyong.com/mysql/where-does-mysql-stored-the-data-in-my-harddisk/).  By overlaying the directory `/tmp/test1` on the host to `/var/lib/mysql`, we "cheat" MySQL to save databases on the host.  So, we can kill the container and restart it, and the database is still there.

  Please be aware that the directory on the host must be empty the first time we run the above command; otherwise, MySQL would fail to initialize.  I figured out this problem after several failures using `docker logs`.