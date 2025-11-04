# Anisble Playground

Each subfolder is an ansible project for experimenting.

## Ansible Concepts

- [doc link](https://docs.ansible.com/ansible/latest/getting_started/basic_concepts.html)

### Control Node

- The machine that runs the ansible CLI tool

### Managed Nodes

- The target devices (servers, machines etc...), basically what the control node
is targetting

### Inventory

- A list of managed nodes, can be used for assigning groups or just individual targets

### Playbooks

- Contains Plays, basically a list plays (recipes) to execute

### Plays

- The main description for the Ansible execution. Declares the managed nodes and the
tasks that execute on the managed nodes.
