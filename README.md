# RHEL 9 hardening role (`rhel9_cis`)

**Ansible hardening role** for **RHEL 9**, generated from the CIS Red Hat Enterprise Linux 9 Benchmark profiles (v2.0.0) in ComplianceAsCode SSG 0.1.82. SSG 0.1.82 implements v2.0.0 of this benchmark. The publisher may have released a newer version, and this role follows ComplianceAsCode, not the publisher's current release.

Part of StigForge, StigReady's public Ansible roles. Role **`rhel9_cis`** · release **`0.3.58`**.

## Before you run this role

Each default below changes how a running host behaves. Read them before you apply the role to a host you depend on.

### Passwords that root sets must meet the password quality rules

_Requirement: ComplianceAsCode rule `accounts_password_pam_enforce_root`, selected by the CIS profile for this product._

**What the role does.** Adds `enforce_for_root` to /etc/security/pwquality.conf (creating the file if needed), where the libpwquality package is installed. pam_pwquality then rejects a password root sets (for root or for another user, with passwd) that fails the length and complexity rules, instead of only warning.

**Who is affected.** Administrators and provisioning scripts that set passwords as root through PAM (passwd): a password that does not meet the quality rules in /etc/security/pwquality.conf is now refused.

**How to change it.** Set `rhel9cis_accounts_password_pam_enforce_root: false` before the first run. If the role has already run, delete the `enforce_for_root` line from /etc/security/pwquality.conf.

**Effect on compliance.** With `rhel9cis_accounts_password_pam_enforce_root` set to false, the role no longer remediates that CIS rule, and an OpenSCAP scan reports it as failing unless the host already meets it.

### sudo asks for the password again after 15 minutes

_Requirement: ComplianceAsCode rule `sudo_require_reauthentication`, selected by the CIS profile for this product._

**What the role does.** Writes `Defaults timestamp_timeout=15` to /etc/sudoers (the value of `rhel9cis_var_sudo_timestamp_timeout`), checking that edit with visudo, and deletes every `Defaults ... timestamp_timeout` line from the files in /etc/sudoers.d (those deletions are not checked with visudo). sudo then caches a password for 15 minutes per terminal instead of the sudo default.

**Who is affected.** Administrators, and scripts or automation, that run sudo with a password: they are prompted again once the cached password expires. A timestamp_timeout someone set in /etc/sudoers.d is removed. Users whose sudoers entry is NOPASSWD are not prompted either way.

**How to change it.** Set `rhel9cis_var_sudo_timestamp_timeout` to the number of minutes sudo should cache a password; the role writes that value. To leave sudo's timeout alone, set `rhel9cis_sudo_require_reauthentication: false` before the first run.

**Effect on compliance.** With `rhel9cis_sudo_require_reauthentication` set to false, the role no longer remediates that CIS rule, and an OpenSCAP scan reports it as failing unless the host already meets it. A `rhel9cis_var_sudo_timestamp_timeout` other than the profile's value is written as set; a scan checks the profile's value, so it reports the rule as failing unless the scan is tailored to the same value.

## Variables

- Per-rule toggles (not every task has one; `defaults/main.yml` lists those that do): `rhel9cis_<rule_id>: true|false`, with each `-` in the rule id written as `_`, e.g. `rhel9cis_kernel_module_usb_storage_disabled` for rule `kernel_module_usb-storage_disabled`; global `stigforge_rules_enabled`
- Settings (the ComplianceAsCode `var_*` values): `rhel9cis_var_<name>`, listed in `defaults/main.yml`. The old unprefixed `var_<name>` is deprecated; it is still read when the prefixed variable is not set. `rhel9cis__ssg_default_var_<name>` holds the ComplianceAsCode value the setting falls back to; set the setting, not that key
- Errors: a rule task that raises an error is skipped and the run goes on to the next rule. Every such rule is recorded in `stigforge_failed_rules`, counted in `stigforge_failed_rule_count`, and reported at the end of the run by a task that shows CHANGED with a message starting `WARNING: N STIG/CIS rule(s) failed and were NOT applied:` followed by the list. By default (`stigforge_strict: false`) the play still succeeds, so check that task's result. Set `stigforge_strict: true` to fail the play when any rule failed; use it in CI and image builds so a rule that was not applied fails the build. Gathering package and service facts is not a rule: if it fails, the run stops, because no rule can be applied without them

## Prefer a ready-made image?

StigReady Applied AMIs for AWS are built with a pinned release of this role, scored with OpenSCAP in the
build, and come with a per-version evidence bundle on request. See [https://stigready.com/applied/](https://stigready.com/applied/).

## Requirements

- ansible-core 2.16 or later on the control node, and root on the target (`become: true`).
- These collections, which the role's tasks call. StigForge syntax-checks the role against these versions:

```bash
ansible-galaxy collection install ansible.posix:1.6.2 community.general:10.7.0
```

Example playbook:

```yaml
- hosts: hardened
  become: true
  roles:
    - rhel9_cis
```

The role has no rollback. Take a snapshot of the host first, and run the play with `--check` before you apply it.

## Choosing a profile

Set `stigforge_profile` to choose what the role applies. The default is `cis-l1`.

| Profile | SSG profile title |
|---|---|
| `cis-l1` | CIS Red Hat Enterprise Linux 9 Benchmark for Level 1 - Server |
| `cis-l2` | CIS Red Hat Enterprise Linux 9 Benchmark for Level 2 - Server |
| `cis-ws-l1` | CIS Red Hat Enterprise Linux 9 Benchmark for Level 1 - Workstation |
| `cis-ws-l2` | CIS Red Hat Enterprise Linux 9 Benchmark for Level 2 - Workstation |

```yaml
- hosts: hardened
  become: true
  vars:
    stigforge_profile: cis-l2
  roles:
    - rhel9_cis
```

StigReady images are built from `cis-l1` and `cis-l2` only; no StigReady image is built from `cis-ws-l1` or `cis-ws-l2`.

## Install

This repository root **is** the Ansible role (Galaxy-style layout). Release metadata and the
scoring helper live under `compliance/` and are not loaded when the role runs.

From **Ansible Galaxy** (namespace `stigready`):

```bash
ansible-galaxy role install stigready.rhel9_cis,0.3.58
```

From **GitHub** (public):

```yaml
# requirements.yml
roles:
  - src: https://github.com/stigready/rhel9-cis
    scm: git
    version: v0.3.58   # or an immutable commit SHA
    name: rhel9_cis
```

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
ansible-playbook -i inventory site.yml   # role: rhel9_cis
```

## Verification status (this release)

This release carries no per-role OpenSCAP score, and no OpenSCAP results ship with it. A container
cannot evaluate most hardening rules, so the role is not scored here. To score a host you hardened
with it, see *Score it yourself*. `compliance/releases/0.3.58/manifest.json` records this.

## Exceptions (excluded from the score gate)

This role has no exceptions of its own: no rule is excluded from the OpenSCAP score gate for this role alone. The shared cloud policy strips a further documented set (for example the bootloader password and smartcard rules).

## Reports & review

- **[reports/index.html](reports/index.html)** — HTML report index
- **[CHANGELOG.md](CHANGELOG.md)** — release notes

## Score it yourself

This repository ships no OpenSCAP results (see *Verification status*). To score a host you
hardened with this role, run `oscap xccdf eval` on it and score the `results.xml` with this role's
exception list: see **[compliance/README.md](compliance/README.md)**.

## Notices

StigForge and StigReady are independent. They are not affiliated with, endorsed by or certified by the Center for Internet Security, Inc. (CIS), the Defense Information Systems Agency (DISA), the U.S. Department of Defense, NIST, Red Hat or the ComplianceAsCode project. "CIS" and "CIS Benchmarks" are trademarks of the Center for Internet Security, Inc. DISA STIGs are DISA publications. Red Hat and Red Hat Enterprise Linux are trademarks or registered trademarks of Red Hat, Inc. or its subsidiaries in the United States and other countries. Linux is the registered trademark of Linus Torvalds in the U.S. and other countries. All trademarks are the property of their respective owners. This role applies ComplianceAsCode (SSG 0.1.82) remediation from SSG's CIS Red Hat Enterprise Linux 9 Benchmark profiles. An OpenSCAP score is a measurement, not a certification.

## License

Copyright (c) 2026 StigReady.

SPDX licence expression: `MIT AND BSD-3-Clause`.

- **[LICENSE](LICENSE)** — the full text of both licences: MIT for StigReady's role packaging, and
  BSD-3-Clause for the task files derived from [ComplianceAsCode/content](https://github.com/ComplianceAsCode/content)
  (Copyright (c) 2012-2017, Red Hat, Inc.).
- **[NOTICE](NOTICE)** — which files carry the BSD-3-Clause terms, and third-party attribution

## Catalog

- [https://stigready.com/#stigforge](https://stigready.com/#stigforge)

