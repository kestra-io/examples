# AWX job template to Kestra flow

This folder is an AWX job template (`linux-patching`) converted to a Kestra flow. The Ansible playbook is unchanged: `flows/linux_patching.yml` clones this repository and runs `playbooks/patch.yml` against `inventory/linux.yml`. It goes with the guide at https://kestra.io/resources/migration/awx.

Create two secrets in the flow's namespace before running it:
- `LINUX_SSH_KEY`: the private key Ansible uses to connect to the hosts.
- `LINUX_KNOWN_HOSTS`: the `ssh-keyscan` output for the hosts, so host keys are verified.

It needs plugin-ansible 3.0 or later.

The IPs in `inventory/linux.yml` are placeholders from 192.0.2.0/24. Replace them with your own hosts.
