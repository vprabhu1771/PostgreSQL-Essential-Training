#  Install & Setup PostgreSQL on VPS (Ubuntu) – Step-by-Step Beginner Guide 🚀 
```
https://www.youtube.com/watch?v=4AEDX5symxc
```

# **Install PostgreSQL and pgAdmin 4 on Ubuntu 24.04 LTS**

You can install **PostgreSQL Server + pgAdmin 4 (GUI)** on Ubuntu 24.04 LTS using the official PostgreSQL and pgAdmin repositories.

The following steps install:

- PostgreSQL database server
- PostgreSQL command-line tools (`psql`)
- pgAdmin 4 Desktop/Web interface
- Database user and password
- Remote connection configuration (optional)

## **Step 1: Update Ubuntu**

Open Terminal:

```
sudo apt update
sudo apt upgrade -y
```

Install required packages:

```
sudo apt install -y curl wget ca-certificates gnupg
```

## **Step 2: Install PostgreSQL**

Ubuntu 24.04 includes PostgreSQL packages in its default repositories.

```
sudo apt install -y postgresql postgresql-contrib
```

Enable PostgreSQL to start automatically:

```
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

Check the service:

```
sudo systemctl status postgresql
```

Check the installed version:

```
psql --version
```

## **Step 3: Configure PostgreSQL password**

Switch to the PostgreSQL administrator:

```
sudo -i -u postgres
```

Open PostgreSQL:

```
psql
```

Set the postgres password:

```
ALTER USER postgres WITH PASSWORD 'YourStrongPassword@123';
```

Exit:

```
\q
```

Return to your normal Linux user:

```
exit
```

## **Step 4: Test PostgreSQL**

Run:

```
psql -h localhost -U postgres -d postgres
```

Enter the password you configured.

If successful, you will see:

```
postgres=#
```

PostgreSQL is now installed and working.

## **Step 5: Install pgAdmin 4**

pgAdmin 4 is available in the official APT repository and supports Ubuntu 24.04.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.pgadmin.org\&sz=32)

pgadmin.org



### **5.1 Add pgAdmin repository**

Run these commands:

```
sudo install -d /etc/apt/keyrings

curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | \
sudo gpg --dearmor --yes -o /etc/apt/keyrings/packages-pgadmin-org.gpg
```

Add the repository:

```
sudo tee /etc/apt/sources.list.d/pgadmin4.sources > /dev/null <<EOF
Types: deb
URIs: https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME})
Suites: pgadmin4
Components: main
Signed-By: /etc/apt/keyrings/packages-pgadmin-org.gpg
EOF
```

Update packages:

```
sudo apt update
```

### **5.2 Install pgAdmin Desktop**

If you are using Ubuntu Desktop, install:

```
sudo apt install -y pgadmin4-desktop
```

Alternatively, if you want pgAdmin accessible through a browser:

```
sudo apt install -y pgadmin4-web
```

For both desktop and web:

```
sudo apt install -y pgadmin4
```

These are the installation options provided by the official pgAdmin project.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.pgadmin.org\&sz=32)

pgadmin.org



## **Step 6: Open pgAdmin 4**

For desktop installation:

1. Open Ubuntu Applications.
2. Search for `pgAdmin 4`.
3. Launch pgAdmin.
4. Set your pgAdmin master password if prompted.

[How to Create a Table in pgAdmin 4](https://images.openai.com/static-rsc-4/S28HjDYfpv55O2DpHKg_kyyEIcfK6dpsjdIqy68omNjXs_i66Xj3h4xPA-cqhH4D7p2rRu6G8uUI91VMJg6dK0bEffDiVDQSYKdOQgo5Qz2qQwGyla51PcJJ9Tc92wVop1IazCmY4gHyESW556DgHJpO9rjswTgTCy4jXbB9GEc?purpose=inline)

[tutorialkart.com](https://www.tutorialkart.com/postgresql/how-to-create-a-table-in-pgadmin-4/?utm_source=chatgpt.com)

## **Step 7: Connect PostgreSQL to pgAdmin**

In pgAdmin:

1. Right-click **Servers**.
2. Select **Register → Server**.
3. Enter the following details.

**General tab**

| Field | Value            |
| ----- | ---------------- |
| Name  | Local PostgreSQL |

**Connection tab**

| Field                | Value                    |
| -------------------- | ------------------------ |
| Host name/address    | `localhost`              |
| Port                 | `5432`                   |
| Maintenance database | `postgres`               |
| Username             | `postgres`               |
| Password             | Your PostgreSQL password |
| Save password        | Yes                      |

Ready to connect

Click **Save**.

You should now see your PostgreSQL server in pgAdmin.

## **Step 8: Create a database and application user**

For application development, create a separate database user rather than using the `postgres` superuser.

Open pgAdmin Query Tool and execute:

```
CREATE USER appuser WITH PASSWORD 'AppPassword@123';

CREATE DATABASE myapp OWNER appuser;
```

Test the connection:

```
psql -h localhost -U appuser -d myapp
```

## **Step 9: Verify PostgreSQL**

Run:

```
sudo systemctl status postgresql
```

Check PostgreSQL version:

```
sudo -u postgres psql -c "SELECT version();"
```

List databases:

```
sudo -u postgres psql -c "\l"
```

## **Installation summary**

**PostgreSQL Server**

postgresql

Install

**PostgreSQL Client**

psql

Install

**pgAdmin 4 Desktop**

pgadmin4-desktop

Install

**PostgreSQL Service**

postgresql.service

Install

## **Official documentation**

- [PostgreSQL – Ubuntu installation](https://www.postgresql.org/download/linux/ubuntu/?utm_source=chatgpt.com)
- [pgAdmin 4 – Official APT installation](https://www.pgadmin.org/download/pgadmin-4-apt/?utm_source=chatgpt.com)
- [PostgreSQL APT repository](https://wiki.postgresql.org/wiki/Apt?utm_source=chatgpt.com)

**One question:** Where are you installing PostgreSQL?

Ubuntu 24.04 Desktop (GUI)

Ubuntu 24.04 Server (SSH / VPS)

Local development + remote application access

Continue setup
