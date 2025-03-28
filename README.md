# Dev Playbook

Personal development environment setup using Ansible, inspired by [geerlingguy/mac-dev-playbook](https://github.com/geerlingguy/mac-dev-playbook).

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
    ansible-playbook main.yaml --ask-become-pass
    ```

### Install on Remote Machines

1. Finish step 1 to 3 from [Installation](#installation).
2. Add an inventory file to this repostory such as `rpi.yaml` with the following content:

    ```yaml
    all:
      hosts:
        raspberrypi.local:
          ansible_user: pi
    ```

    > [!NOTE]
    > Change `raspberrypi.local` to the IP address of your remote machine and `pi` to the username of your remote machine.

3. Run the playbook.

    ```bash
    ansible-playbook main.yaml remote.yaml --ask-pass --ask-become-pass -i rpi.yaml
    ```

This will also add the SSH key to the remote machine. After this, you can run the playbook without the `--ask-pass` option.

## Linting

This repository uses both [ansible-lint](https://ansible.readthedocs.io/projects/lint) and [yamllint](https://yamllint.readthedocs.io/en/stable/index.htmlhttps://yamllint.readthedocs.io) for linting.

1. Install ansible-lint and yamllint.

    ```bash
    # activate the python virtual environment
    pip install ansible-lint yamllint
    ```

2. Run ansible-lint

    ```bash
    ansible-lint
    ```

3. Run yamllint

    ```bash
    yamllint .
    ```

### Configuration

- ansible-lint: [`.ansible-lint`](.ansible-lint) ([reference](https://ansible.readthedocs.io/projects/lint/configuring))
- yamllint: [`.yamllint`](.yamllint) ([reference](https://yamllint.readthedocs.io/en/stable/configuration.html))
