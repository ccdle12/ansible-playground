# Quickstart

This is the example quickstart project from the docs.

## Inventory

1. `inventory.ini` or `inventory.yaml` can be used to contain the server addresses and resources.

2. We can list the inventorys using `.ini` or `.json`

```sh
ansible-inventory -i inventory.ini --list
```

3. We can ping the inventory

```sh
ansible myhosts -m ping -i inventory.ini
```

## Playbook

This is an automation blueprint used to deploy and configure nodes.

- `Playbook`: A list of plays that defines the order that Ansible operates.

- `Play`: An ordered list of tasks to execute.

- `Task`: A single module that defines operations for Ansible to perform.

- `Module`: A unit of code or binary that ansible runs on nodes.

The `playbook.ini` file uses the declared hosts in `inventory.ini` and creates two tasks:

- Pings the hosts
- Prints a debug message

To run the playbook:

`ansible-playbook -i inventory.ini playbook.yaml`
