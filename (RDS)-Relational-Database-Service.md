* List all RDS instances: `aws rds describe-db-instances`

* Create a new RDS instance: `aws rds create-db-instance --db-instance-identifier <instance-id> --db-instance-class <instance-class> --engine <database-engine> --master-username <username> --master-user-password <password>`

* Delete an RDS instance: `aws rds delete-db-instance --db-instance-identifier <instance-id> --skip-final-snapshot`

* Modify an RDS instance: `aws rds modify-db-instance --db-instance-identifier <instance-id> --db-instance-class <instance-class>`

* List all RDS option groups: `aws rds describe-option-groups`

* Create a new RDS option group: `aws rds create-option-group --option-group-name <option-group-name> --engine-name <database-engine> --major-engine-version <major-version> --option-group-description <description>`

* Delete an RDS option group: `aws rds delete-option-group --option-group-name <option-group-name>`

* List all RDS parameter groups: `aws rds describe-db-parameter-groups`

* Create a new RDS parameter group: `aws rds create-db-parameter-group --db-parameter-group-name <parameter-group-name> --family <parameter-family> --description <description>`

* Delete an RDS parameter group: `aws rds delete-db-parameter-group --db-parameter-group-name <parameter-group-name>`

* List all RDS snapshots: `aws rds describe-db-snapshots`

* Create a new RDS snapshot: `aws rds create-db-snapshot --db-instance-identifier <instance-id> --db-snapshot-identifier <snapshot-id>`

* Delete an RDS snapshot: `aws rds delete-db-snapshot --db-snapshot-identifier <snapshot-id>`

* List all available RDS database engines: `aws rds describe-db-engine-versions`

Please ensure that you have the necessary permissions to perform these actions before executing the commands. Replace `<instance-id>, <instance-class>, <database-engine>, <username>, <password>, <option-group-name>, <major-version>, <description>, <parameter-group-name>, and <snapshot-id>` with actual values specific to your RDS resources.