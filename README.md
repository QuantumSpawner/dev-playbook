# Dev Playbook

Personal development environment setup using Ansible.

## Installation

1. Clone this repository and change directory to it.

    ```bash
    git clone --recurse-submodules git@github.com:QuantumSpawner/dev-playbook.git
    cd dev-playbook
    ```

2. [Install Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html)

    1. Setup python virtual environment and activate it.

        ```bash
        python3 -m venv .venv
        . .venv/bin/activate
        ```

    2. Install Ansible.

        ```bash
        pip install ansible
        ```

3. Install required Ansible roles.

    ```bash
    ansible-galaxy install -r requirements.yaml
    ```

4. Run the playbook.

    ```bash
    ansible-playbook main.yaml -J
    ```
