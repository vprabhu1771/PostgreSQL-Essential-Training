The error occurs because your Ubuntu system has **two pgAdmin repository entries using different GPG key paths**:

- `/usr/share/keyrings/packages-pgadmin-org.gpg`
- `/etc/apt/keyrings/packages-pgadmin-org.gpg`

APT considers these conflicting configurations for the same repository.

### **Step 1: Find duplicate pgAdmin repository entries**

Run:

```
sudo grep -Rni "pgadmin4" /etc/apt/sources.list /etc/apt/sources.list.d/
```

You will probably find two entries.

### **Step 2: Remove the old repository configuration**

To avoid conflicts, remove the existing pgAdmin source files:

```
sudo rm -f /etc/apt/sources.list.d/pgadmin4.list
sudo rm -f /etc/apt/sources.list.d/pgadmin4.sources
```

If the search in Step 1 shows another pgAdmin entry in a differently named file, remove or edit that duplicate too.

### **Step 3: Configure one GPG key**

Use `/etc/apt/keyrings/` consistently:

```
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | \
sudo gpg --dearmor --yes -o /etc/apt/keyrings/packages-pgadmin-org.gpg

sudo chmod 644 /etc/apt/keyrings/packages-pgadmin-org.gpg
```

### **Step 4: Add the pgAdmin repository**

```
echo "deb [signed-by=/etc/apt/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" | \
sudo tee /etc/apt/sources.list.d/pgadmin4.list
```

### **Step 5: Update Ubuntu packages**

```
sudo apt clean
sudo apt update
```

### **Step 6: Install pgAdmin 4**

For Ubuntu Desktop:

```
sudo apt install pgadmin4
```

For Ubuntu VPS (Web mode):

```
sudo apt install pgadmin4-web
```

Then configure pgAdmin:

```
sudo /usr/pgadmin4/bin/setup-web.sh
```

Access it through:

```
http://YOUR_SERVER_IP/pgadmin4
```



Expected result

&#x20;APT should update without the `Conflicting values set for option Signed-By` error.



**Important:** Since your repository currently points to `jammy`, verify your Ubuntu version with:

```
lsb_release -a
```

Ubuntu 24.04 should use `noble`, not `jammy`. The repository command above automatically selects the correct codename.
