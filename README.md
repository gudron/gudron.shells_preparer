gudron.shells_preparer
======================

Ansible role for preprare user shell environment

Supported Platforms
-------------------

The role is tested and declared for the following platforms:

  * Ubuntu 26.04 (resolute)
  * Ubuntu 24.04 (noble)
  * Debian 13 (trixie)
  * Debian 12 (bookworm)

Legacy platforms (Ubuntu 16.04/18.04, Debian 8/9, Alpine 3.11) are no
longer declared as supported: they are EOL and are not covered by the
molecule test scenario anymore.

Role Variables
--------------

### General variables
  * `to_prepare: list`
    List of shell's where the environment will be prepared.
    
    * `name: string` 
      The name of the user to configure the shell environment.

    * `shell: string` 
      The name of the shell for the environment will be prepared. 
      
      Currently supported `zsh`.
    
    * `shell_params: dict` 
      Dict with shell environment variables.

    * `plugins: list` 
      List of shell plugins will be installed.

  Full example: [defaults/main.yml](defaults/main.yml).

Instalation
-----------

Add **gudron.shells_preparer** role to your *requirements* file.

```yaml
  - src: git@github.com:gudron/gudron.shells_preparer.git
    scm: git
    version: master
```

Install roles via **ansible-galaxy** tool.

```bash
ansible-galaxy install -p roles -r requirements.yml
```

Example Playbook
----------------

    - hosts: example_project:&example_project_stage
      any_errors_fatal: "{{ any_errors_fatal | default(true) }}"
      gather_facts: True

      roles:
        - name: gudron.shells_preparer
          vars: 
            to_prepare:
              - name: example_user
                shell: /bin/zsh
                shell_params:
                  ZSH_THEME: agnoster
                plugins:
                  - git
                  - docker-compose

Running Tests
-------------

The role has a molecule test scenario (`molecule/default`) that checks the
role on the supported platforms using docker containers.

Requirements:

  * running docker daemon
  * `molecule` with the docker driver (`molecule-plugins[docker]`)
  * containers must have network access (the role downloads the oh-my-zsh
    installer and installs packages via apt)

Run the full test sequence (create, converge, idempotence, verify, destroy)
from the role root:

```bash
molecule test
```

License
-------

Apache 2.0
