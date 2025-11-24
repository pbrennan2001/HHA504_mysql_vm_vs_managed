# MySQL on VM vs Managed Service (SQLAlchemy + pandas)

Cloud Chosen: Google CLoud Platform
Region: us-central1 (Iowa)

## Steps for Access

### VM MySQL

* Create VM on GCP with Ubuntu
* Create firewall rules for ports 22 and 3306
* Run commands listed in setup_notes_vm.md
* Update .env file with proper information
* Run vm_demo.py to create table in database

### Managed MySQL

* Under Cloud SQL, create MySQL instance
* Add network access for Public IP (host)
* Create new user
* Populate .env with proper information
* Run managed_demo.py
Incomplete

## Connection String Patterns

VM: mysql+pymysql://{VM_DB_USER}:{VM_DB_PASS}@{VM_DB_HOST}:3306/{VM_DB_NAME}
Managed: mysql+pymysql://{MAN_DB_USER}:{MAN_DB_PASS}@{MAN_DB_HOST}:3306/{MAN_DB_NAME}

## Screenshots/Links

### VM
![VM](screenshots/vm/vm_creation.png)

![VM](screenshots/vm/3306_open.png)

![VM](screenshots/vm/working_vm.png)

### Managed

![VM](screenshots/managed/managed_network.png)

![VM](screenshots/managed/managed_user.png)

![VM](screenshots/managed/managed_error.png)