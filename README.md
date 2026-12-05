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
      The full path to the shell binary for the environment will be
      prepared (e.g. `/bin/zsh`, `/usr/bin/fish`).
      
      Currently supported `zsh`, `fish`.
    
    * `shell_params: dict` 
      Dict with shell environment variables.

    * `plugins: list` 
      List of shell plugins will be installed. Supported for `zsh` only;
      ignored for `fish`.

  Full example: [defaults/main.yml](defaults/main.yml).

### Environment banner variables

  * `shells_env_banner_enabled: bool`
    Deploy the sticky environment banner mechanism (default: `false`).
    When set to `false`, the role removes every banner artifact from the
    system.

  * `shells_env_name: string`
    Environment name shown in the banner line (default: `"PRODUCTION"`).

  * `shells_env_banner_bg_color: string`
    ANSI background color code of the banner bar (default: `"41"`):
    `41` — red, `42` — green, `43` — yellow.

  * `shells_env_banner_text: string`
    Banner line template (default:
    ` [!] {{ shells_env_name }} SERVER | HOST: __HOSTNAME__ | IP: __IP__ | USER: __USER__ | SHELL: __SHELL__ `).
    Jinja2 expressions (e.g. the `shells_env_name` reference) are rendered
    on the Ansible controller, while the `__HOSTNAME__`, `__IP__`,
    `__USER__` and `__SHELL__` placeholders are substituted with runtime
    values on the target host by the deployed banner code.

Supported shells
----------------

### zsh

The role installs oh-my-zsh for the user and renders the
`~/.config/zsh/main.sh` settings file (shell parameters and plugins),
including it into the user `~/.zshrc`.

### fish

The role renders the `~/.config/fish/config.fish` settings file for the
user: every entry of `shell_params` is rendered as a global exported
variable in fish syntax:

```fish
set -gx KEY VALUE
```

Values are inserted as is (no additional escaping is applied). The role
assigns the full path from the `shell` field as the user login shell.

The role does not install any packages: the `fish` package is expected to
be preinstalled and registered in `/etc/shells` (e.g. by the
`gudron.shells` role). The `plugins` field is not supported for fish.

Environment banner
------------------

The role can deploy a sticky environment banner: an informational bar
pinned to the first terminal line that signals the environment (e.g.
PRODUCTION) of the host. The bar is drawn with ANSI DECSTBM (scroll
region) escape sequences, so it does not scroll away with the terminal
output. The banner is redrawn before every interactive prompt — including
after `clear` — and on terminal resize (SIGWINCH), and the scroll region
is reset on shell exit so the terminal returns to normal scrolling.

The feature is disabled by default; see the environment banner variables
in the Role Variables section. Example `group_vars/production.yml`
enabling a red PRODUCTION banner:

```yaml
shells_env_banner_enabled: true
shells_env_name: "PRODUCTION"
shells_env_banner_bg_color: "41"  # 41 - red, 43 - yellow, 42 - green
```

### Limitations

  * The banner is drawn in interactive sessions only: the deployed POSIX
    script starts with a `$-` interactive-session guard and the fish
    integration is wrapped in `status is-interactive`, so non-interactive
    protocols (scp, sftp, rsync, Ansible modules) are not affected and
    their output stays free of escape sequences.
  * Supported shells: bash, zsh, dash, ash (including Alpine/BusyBox at
    the POSIX compatibility level) and fish.
  * Supported OS families: Debian/Ubuntu are covered by the molecule test
    matrix; RHEL/CentOS and Alpine are statically supported — the
    mechanism is strict POSIX sh with BusyBox-compatible utilities, but
    these families are not covered by the molecule test matrix.
  * The dash/ash prompt hook draws the bar to `/dev/tty`; without an
    attached terminal the banner is drawn only once, when the shell
    starts.

### fish specifics

fish does not read `/etc/profile` or `/etc/profile.d/*.sh`, so the fish
integration is rendered into the per-user `~/.config/fish/config.fish`
(template [templates/fish.config.fish.j2](templates/fish.config.fish.j2))
and applies to the users configured with the fish shell in `to_prepare`.
The banner drawing function is implemented in native fish syntax and is
registered as event handlers inside an `if status is-interactive` block:

  * `function draw_env_bar --on-event fish_prompt` — redraws the banner
    before every prompt, running alongside a user-defined `fish_prompt`
    function without overriding it;
  * `function draw_env_bar_on_winch --on-signal WINCH` — redraws the
    banner on terminal resize;
  * `function draw_env_bar_on_exit --on-event fish_exit` — resets the
    scroll region on shell exit.

### Implementation structure

The banner setup is system-wide and lives in
[tasks/prepare/env_banner.yml](tasks/prepare/env_banner.yml), included
from [tasks/prepare.yml](tasks/prepare.yml) outside the per-shell loop:

  * `/etc/profile.d/env-sticky-bar.sh` — the POSIX banner script sourced
    by login shells (bash, zsh, dash, ash);
  * a prompt redraw hook in `/etc/bash.bashrc` (block markers
    `# BEGIN/END ANSIBLE MANAGED ENV STICKY BAR PROMPT`);
  * an `export ENV="/etc/shinit"` block in `/etc/profile` (block markers
    `# BEGIN/END ANSIBLE MANAGED ENV STICKY BAR`), so interactive
    non-login dash/ash sessions source `/etc/shinit`;
  * `/etc/shinit` — loads the banner function and hooks the prompt for
    interactive non-login dash/ash sessions.

When `shells_env_banner_enabled` is `false`, every artifact listed above
is removed, rolling the system back.

The banner templates follow the "one shell — one template file"
convention under [templates/env_banner/](templates/env_banner/): the
drawing mechanism is the shared POSIX fragment `draw_env_bar.sh.j2`
included by the per-shell `banner.<shell>.j2` templates, and the prompt
integration fragments are the per-shell `prompt.<shell>.j2` templates.
The bash hook appends a wrapper to `PROMPT_COMMAND` in the system
bashrc; the zsh hook appends the banner function to `precmd_functions`
in the per-user `~/.config/zsh/main.sh`
(template [templates/shellrc.main.j2](templates/shellrc.main.j2)); the
dash/ash hook redraws the banner via a `PS1` command substitution.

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
