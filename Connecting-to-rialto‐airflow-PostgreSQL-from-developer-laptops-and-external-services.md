This is done in order to use e.g. Tableau Desktop, pgAdmin, or Tableau Server against a deployed environment's DB.

The rialto-airflow Postgres database was designed to be a data source for exploring Stanford publication data using SQL.  Software such as the [pgAdmin](https://www.pgadmin.org/download/) desktop tool or [Tableau Desktop](https://www.tableau.com/products/desktop) can be used to query the production database, with a little bit of initial configuration and setup. This configuration is needed because the database sits behind a firewall, and runs on a separate server from rialto-airflow.  The database VM only accepts connections from rialto-airflow and a limited list of other VMs, such as Stanford's Tableau Server installation.

First time setup high level summary:
1. Connect to Stanford VPN.
2. Get a kerberos ticket.
3. Configure your .ssh config file.
4. SSH into the rialto airflow server (not the database server!) so you can get the Postgres username and password.
5. Configure your pgAdmin connection string.

Each time you want to connect:
1. Connect to Stanford VPN.
2. Get a kerberos ticket.
3. Open the VPN tunnel in a terminal session and keep it open.
4. Launch pgAdmin or whatever tool you are using to connect to Postgres.

Full details below.

## Connect to VPN

You will need to connect to the Stanford VPN in order to communicate with the database server:

See: https://uit.stanford.edu/service/vpn

## Authentication with Kerberos 

You will need to ensure you have an active Kerberos ticket in order to establish an ssh connection to the database server:

See: https://uit.stanford.edu/service/kerberos/user_guide/commands

Often done with `kinit` followed by entering your SUNET password.

## SSH Configuration

You will need to add to or create a `~/.ssh/config` file in your home directory on your computer which has the following lines in it:

```
Host rialto-db-prod
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  User PUTYOURSUNETIDHERE
  Hostname sul-rialto-airflow-db-prod
  LocalForward 9999 localhost:5432

Host rialto-db-stage
  GSSAPIAuthentication yes
  GSSAPIDelegateCredentials yes
  User PUTYOURSUNETIDHERE
  Hostname sul-rialto-airflow-db-stage
  LocalForward 9999 localhost:5432
```

This will allow you to create a SSH tunnel from port 9999 on your computer to the database server.

## SSH tunnel

Every time you want to connect to the server you will need koin the Stanford VPN and then open the tunnel, which should prompt you to log in via Duo:

```
ssh -N rialto-db-prod
```

You will need to leave this terminal open while you want the tunnel to be active (i.e. anytime you are actively connecting to pgAdmin or postgres). To close it you can `ctrl-c`. If your network connection drops, the tunnel will be closed and you will need to re-open it.

Note that you may get a Duo push twice when opening the tunnel.  This is what it should look like (remember to leave that terminal window open!)

<img alt="Screenshot 2025-08-15 at 1 06 28 PM" src="https://github.com/user-attachments/assets/cbdead1d-e926-4667-90f9-aae6f4a937e5" />


## Configure the software you're using to connect

### Configure pgAdmin

The postgres connection goes through your local VPN tunnel, so it will be `localhost` with port `9999`.  In other words, pgAdmin thinks the postgres server is running on your laptop with port 9999, but the VPN tunnel you have open via the `ssh` command above will direct these calls on to the *actual* Postgres server, which is on campus.

The username and password for the database are most easily obtained by SSHing into the `sul-rialto-airflow-[stage|prod]` server and looking at the environment variables (this is the rialto airflow server itself, NOT the database server).  Note that if you do not have the ability to log into the sul-rialto-airflow-prod, you may need to set up the jump host in your .ssh/config file.  See https://github.com/sul-dlss/DeveloperPlaybook/blob/main/best-practices/ssh_configuration.md

```
ssh rialto@sul-rialto-airflow-prod.stanford.edu

echo $DATABASE_USERNAME
echo $DATABASE_PASSWORD

exit
``` 

Alternatively, the read-only Postgres user is available here:

```
ssh rialto@sul-rialto-airflow-db-prod.stanford.edu

cat .pgpass
localhost:5432:postgres:READ_ONLY_USERNAME_IS_HERE:READ_ONLY_PASSWORD_IS_HERE

exit
```

In summary, the postgres connection string on your laptop to use for pgAdmin is:
```
Host name/address: localhost
Port: 9999
Username: (get it from the airflow server as shown above)
Password: (get it from the airflow server as shown above)
```

### Configure Tableau

#### Tableau Desktop

The instructions for hostname and port to use, and for how to obtain username/password for the DB, should be the same for Tableau Desktop as for pgAdmin.

Some Tableau specific pointers:
* Configure the connection to use SSL.  That's safer, and it works in our testing so far.
* You will likely have to install a PostgreSQL JDBC driver for Tableau Desktop to use.  If you create a connection "To a Server", it should link you to the drivers you need.
  * As of Aug 2025, there are instructions [here](https://help.tableau.com/current/pro/desktop/en-us/examples_postgresql.htm), with a link to the driver `.jar` file and the location to place it.
  * After obtaining the `.jar` and putting it in the expected location, you may have to restart Tableau Desktop for it to be picked up.

#### Tableau Server

The workbooks editing capabilities in Tableau Server are very limited. You can make minor changes but you cannot `Replace Data Source`. To connect a Tableau Workbook to a Postgres database, you need to follow the instructions above and then publish the workbook. Once the workbooks is published the connecting the the database will break since Tableau Server will not be able to access the database as localhost on port 9999. You can, however, edit the data connection from the Tableau Server UI.

<img alt="Screenshot 2025-08-21 at 1 59 23 PM" src="https://github.com/user-attachments/assets/f922a306-110a-4207-86b2-3f4656cc2939" />

In the popup box you can enter the correct database name and port and select `Embedded password in connection`:
* Server name: `sul-rialto-airflow-db-prod`
* Server port: `5432`
* Username: `analyst`
<img width=700 alt="Screenshot 2025-08-21 at 2 01 52 PM" src="https://github.com/user-attachments/assets/6d2fc8ef-5cec-4092-aca4-133a42c421f3" />
