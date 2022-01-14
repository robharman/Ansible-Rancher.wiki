## Security concerns
- While there's a basic server hardening performed on the host, the Kubernetes cluster does not have much/any hardening performed on it.
- You may not want all the packages that are installed in the `install_common` task in the `common` role.
- Ideally, we should all be using ssh certificates instead of ssh keys.
- This allows the ansible user to run kubectl commands, this may or may not be permissible for you.
- The auditd configuration in roles/common/tasks/harden_ubuntu should be tuned to your requirements. As is, this just audits all sudo commands.
- This dynamically generates ssh keys for the rancher user on each host, and temporarily copies the public key to the Ansible server before adding them to the rancher user's `authorized_keys` file. This may not be what you want.
- There's no vault here for anything, and you do need to be able to copy a private key and set the bootstrap password for the Rancher admin page.
