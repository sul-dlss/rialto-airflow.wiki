The rialto-airflow Postgres database was designed to be a data source for exploring Stanford publication data using SQL. The [pgAdmin4]() desktop tool can be used to query the production database, with a little bit of initial configuration and setup. This configuration is needed because the database sits behind a firewall, and runs on a separate server from rialto-airflow which only accepts connections from rialto-airflow.

## Connect to VPN

You will need to connect to the Stanford VPN in order to communicate with the database server:

See: https://uit.stanford.edu/service/vpn

## Authentication with Kerberos 

You will need to ensure you have an active Kerberos ticket in order to establish an ssh connection to the database server:

See: https://uit.stanford.edu/service/kerberos/user_guide/commands

## SSH Configuration

You will need to add to or create a `~/.ssh/config` file in your home directory on your computer which has the following lines in it:

```
Host rialto-db
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  User edsu
  Hostname sul-rialto-airflow-db-prod
  LocalForward 9999 localhost:5432
```

This will allow you to create a SSH tunnel from port 9999 on your computer to the database server.

## SSH tunnel

Every time you want to connect to the server you will need to start an SSH tunnel, which should prompt you to log in via Duo:

```
ssh -N rialto-db
```

You will need to leave this terminal open while you want the tunnel to be active. To close it you can `ctrl-c`.

<img width="1440" alt="Screenshot 2025-04-03 at 12 02 24 PM" src="https://github.com/user-attachments/assets/73ecf48c-a9f7-4a69-9184-5da50e18c738" />

## Configure pgAdmin4

The hostname is your VPN tunnel, so `localhost` with port `9999`

The username and password are most easily obtained by SSHing into the `sul-rialto-airflow-prod` server and looking at the environment variables:

```
ssh rialto@sul-rialto-airflow-prod.stanford.edu

echo $DATABASE_USERNAME

echo $DATABASE_PASSWORD
``` 