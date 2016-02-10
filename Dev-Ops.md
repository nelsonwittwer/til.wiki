# DevOps

## Setup New Box

#### Create Deploy User
[Create Deploy User / Disable Root SSH](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)
Important to not use Root for ssh and running services. Use another user (deploy) instead.

#### Setup Postgres
[Install PG and create user](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-14-04)


## Deploy Rails

#### With Capistrano, Puma, Nginx
[Digital Ocean Guide](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)

## Business Continuity

#### Dump and Restore
[PG docs](http://www.postgresql.org/docs/9.5/static/backup-dump.html)

#### SCP - File Transfer

Copy the file "foobar.txt" from a remote host to the local host

```bash
$ scp your_username@remotehost.edu:foobar.txt /some/local/directory
```

Copy the file "foobar.txt" from the local host to a remote host

```bash
$ scp foobar.txt your_username@remotehost.edu:/some/remote/directory
```