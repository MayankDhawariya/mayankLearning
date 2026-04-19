# ansible


# To run playbook
- ansible-playbook -i inventory write-file.yml

- inventory: Stores the host & variable details


# Run playbook with password prompt
- ansible-playbook -i inventory -u ansible --ask-pass write-file.yml


# Idempotence
- I can re-run a piece of automation as many times as I want, & it will only make a change when necessary.
![alt text](image.png)


# Variables
- Information gathering
- Adds flexibility
- {{ variable_name_here }}
- 22 level of precedence 
- username/pwd being placed in inventory
- Example: set_facts module, vars sections, registering contents of tasks 


# Conditionals
- when
- comparators: < , > , == , !=



# AWXs ( AWX & its derivatives like Ascender & AAP )
- Air traffic controllers for Ansible
- Who can do what, when, & where
- GUI eases transition for other admins
- APIs:
    - Network Monitoring
    - Pipelines
    - ITSM ( IT service management )
- RBAC ( Role Based Access Control )
    - Assign permissions inside the platform
    - Permissions on inventories, credentials, playbooks, playbook execution
    - Automation protection & sharing
- Inventory
    - Stored in DB instead of files
    - Easier dynamic inventories
- View detailed logs
- Schedule automation
- Perform external authentication
- Use secret engines
- Ship logs off for compliance