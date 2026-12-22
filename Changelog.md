# Changes to SUSE 16 CIS

# Based on CIS SUSE Linux Enterprise 16 Benchmark v1.0.0

## CIS Benchmark 1.0.0
## December 2026 - QA fixes

- crypto policy handler and 1.6.2 use FIPS on FIPS hosts
- 1.6.x crypto-policies-scripts installed before the policy is read
- restart and reload handlers skip services that are not running
- 5.4.1.1-5.4.1.3 stricter login.defs values kept
- 5.4.1.5 stricter INACTIVE value kept
- auditd vendor task,never rules commented out
- post tasks no longer run for every tag, sysctl update and initrd rebuild tagged sysctl
- 1.1.1.10 runs the benchmark audit script, warns only when modules need review
- 6.2.2.4 warning when space_left_action is email and no MTA is installed
- audit_only in check mode stops the host
- discovery commands no longer hide errors with failed_when false (main, prelim, 5.4.x, 6.1.1.7, 6.2.4.x, 7.2.x)
- check mode skips tasks whose package is not installed (chrony, cron, sudo, rsyslog, logrotate, audit, aide, acl)
- check mode skips 1.5 and 3.3 sysctl tasks without procps, 4.1.2 without firewalld, 6.3.2 aide cron without cron
- pre and post remediation audits skipped in check mode
- 1.1.1.x: fs_with_cves.sh reports loaded modules, exact module name match
- 1.1.1.x, 3.2.x module unload failures without a return code no longer pass
- 1.2.2.1 update retried once when a Python update interrupts the package module
- 1.6.x crypto policy reapplied when the policy files changed
- 1.8.6 every Enable=true in the xdmcp section commented out
- 4.1.3 skipped in check mode when firewalld is not installed, wait skipped in check mode
- 5.3.2.4.4 pam_unix use_authtok reapplied after pam-config updates
- 5.4.2.2 uid 0 and root-home accounts warned, not moved
- 6.1.3.1 boot.log mode kept across reboots (tmpfiles override)
- 6.2.1.2 loaded audit rules flushed before each load, auditd starts when rules.d already has rules
- audit output fetch and copy warn when a file cannot be collected
- previous audit content no longer removed before copy
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: subscriber release tag (sub-cisX.Y.Z-rN) created on each merge
- ci: Dependabot minor and patch updates merged automatically
- ci: aws-actions/configure-aws-credentials 6.3.3
- README: pipeline badges read the published results

## November 2026 - QA fixes

- 1.1.1.1, 1.1.1.3-1.1.1.6 modprobe install files written with copy, symlinks replaced
- 1.1.1.x module unload in use sets reboot required, builtin modules skipped
- 1.1.1.10 discovery runs in check mode
- 1.1.2.x.1 partition warnings now fire
- 1.1.2.1.2-1.1.2.1.4 options applied to a tmpfs /tmp in fstab
- 1.2.1.1 key checks run in check mode
- 1.2.1.2 gpgcheck fixed in zypp.conf
- 1.2.1.2, 1.2.1.3 repo discovery always runs
- 1.2.1.5 vendor zypp.conf copied to /etc before solver.onlyRequires is set
- 1.3.1.2 selinux=0 and enforcing=0 removed from grub defaults
- 1.3.1.2 skipped when /etc/default/grub is absent
- 1.3.1.5, 1.3.1.6 relabel flagged when SELinux is not running, reboot only when the flag is created
- 1.4.1 grub password file mode 0500, no_log
- 1.4.2 grub.cfg no longer created
- 1.5.1-1.5.7 conflicting sysctl entries commented out
- 1.5.x sysctl tasks set the live value only, ignoreerrors removed
- 1.5.x sysctl file discovery always runs, tolerates a dangling 99-sysctl.conf link
- 1.5.5, 1.5.7 compliant running values kept
- 1.5.6 randomize_va_space written under its own toggle
- 1.5.8, 1.5.9 coredump settings written with ini_file
- 1.6.x crypto policy discovered for every crypto control
- 1.6.2 sets the configured policy when the live policy differs
- 1.6.3 CRYPTO_POLICY commented out in /etc/sysconfig/ssh
- 1.6.4-1.6.7 policy reapplied when the live policy lacks the module
- 1.6.7 task names read chacha20-poly1305
- 1.7.5, 1.7.9 sshd Banner key matched in any case
- 1.7.5 OS name removed from the banner in any case
- 1.7.6, 1.7.7, 1.7.8 skipped when the file is absent
- 1.8.4 uses suse16cis_dconf_db_name
- 1.8.5 user profile configured
- 1.8.6 Enable=true commented out in the xdmcp block only
- 1.8.7 WaylandEnable set in the [daemon] section
- section 1.8 heading reads GNOME
- 2.1.1 autofs masked when the package is absent
- 2.1.7, 2.1.8, 2.1.9 package removal no longer gated on non-SUSE package names
- 2.1.8 automation tag typo removed
- 2.1.18 nginx removed or masked
- 2.1.20 skipped when suse16cis_gui is true
- 2.3.1.1 -u chrony added to quoted, unquoted or empty chronyd OPTIONS, other options kept
- 2.3.1.1 timesyncd.conf.d directory created, timesyncd restarted on change
- 3.1.2 wireless discovery loops over /sys/class/net, skips interfaces without a driver module
- 3.2.x modules unloaded, built-in modules skipped, in-use modules set reboot required
- 3.3.x conflicting sysctl entries commented out
- 3.3.x sysctl tasks set the live value only, ignoreerrors removed
- 3.3.x sysctl files rediscovered after section 2
- 3.3.2.x skipped when the kernel has no IPv6
- 3.3.x routing controls skipped when suse16cis_is_router is true
- 4.1.2 backend change reloads firewalld
- 4.1.4 active zone targets read from permanent config
- 4.1.4 vendor docker zone set to DROP when docker is not installed
- 4.1.6 rich rules read from permanent config, ipv6 rule no longer re-added every run
- 4.1.7 services and ports listed for every active zone
- 4.1.8 warning only when the default zone is not drop
- 5.1.1 sshd_config files found before permissions are set
- 5.1.x sshd_config Include added when an admin sshd_config exists
- 5.1.x CIS sshd settings above the Include commented out, selected by the same tags as the drop-ins
- 5.1.x Include and comment-out skipped when suse16cis_sshd_config_file is a drop-in
- 5.1.6, 5.1.12, 5.1.15 crypto policy set when the template changes or the live policy lacks the module
- 5.1.12 KexAlgorithms drop-in written when NO-SHA1 is already set
- 5.1.15 MACs drop-in written when NO-SSHWEAKMACS is already set
- 5.1.7 ClientAliveCountMax drop-in created in check mode
- 5.1.23 mlkem768x25519-sha256 required on OpenSSH 9.9 and later
- 5.1.24 ListenAddress written to a drop-in, sshd_config entries commented out
- 5.1.x sshd settings in one 00-cis-sshd.conf drop-in (suse16cis_sshd_cis_conf), read before vendor drop-ins
- 5.2.2 !use_pty removed from sudoers files
- 5.2.4 empty NOPASSWD exclude list handled
- 5.2.6 existing timestamp_timeout values set, including negative values
- 5.2.7 vendor su PAM file copied before pam_wheel is set
- 5.3.2.2.x pwquality.conf.d files cleaned, active lines commented out
- 5.3.2.4.2 remember removed with pam-config
- 5.3.2.4.4 use_authtok added when missing
- 5.4.1.x vendor login.defs copied before editing, created in check mode
- 5.4.1.1-5.4.1.3 forced password ages also applied to root when it has a password hash
- 5.4.1.1-5.4.1.3 account discovery matches password hashes
- 5.4.1.1, 5.4.1.2 user module never creates a home directory
- 5.4.1.5 INACTIVE default matched exactly
- 5.4.2.1 other UID 0 accounts locked with the user module and warned
- 5.4.2.2 GID 0 accounts moved to their own group instead of deleted
- 5.4.2.2, 5.4.2.3 GID 0 discovery matches whole names
- 5.4.2.3 tagged audit
- 5.4.2.5 root PATH trailing colon check fixed, empty and . entries warned
- 5.4.2.6 root umask set in .bashrc and .bash_profile, stricter values left unchanged
- 5.4.2.7 system accounts selected by UID
- 5.4.2.7 accounts set to nologin dropped from the interactive user list
- 5.4.2.7, 5.4.2.8 account names matched exactly, no home directories created
- 5.4.3.1 nologin lines in /etc/shells commented out
- 5.4.3.3 login.defs UMASK set without rewriting comments
- 5.4.3.4 profile umask tasks moved from 5.4.3.3, weak /etc/profile umask tightened
- 6.1.1.3, 6.1.1.4 journald settings follow their own toggles
- 6.1.1.3-6.1.1.6 journald.conf.d created when missing
- 6.1.1.5 journald ForwardToSyslog set to yes
- 6.1.1.5, 6.1.2.3 other ForwardToSyslog entries commented out
- 6.1.1.6 journald.conf comment-out no longer fails when the file exists
- 6.1.1.6 rotation change restarts journald
- 6.1.1.7 override warning count reads the override file result
- 6.1.2.x applied only when suse16cis_syslog is rsyslog
- 6.1.2.3 ForwardToSyslog set in a journald drop-in, journald restarted
- 6.1.2.5, 6.1.2.8 named PATCH
- 6.1.2.6 skipped when 6.1.2.10 forwards with gtls
- 6.1.2.7 log host imtcp lines matched and uncommented
- 6.1.2.10 applied only with suse16cis_remote_log_server
- 6.1.3.1 log files found recursively, following symlinks
- 6.1.3.1 file classes and owner rules match the benchmark audit
- 6.1.3.1 klog.service creates boot.msg with UMask 0027
- 6.2.3.9 privileged commands discovered on every local mount
- 6.2.3.9 auditd template guarded against an undefined discovery
- 6.2.4.1 audit log directory falls back to /var/log/audit
- 6.2.4.3 audit log owner discovery uses find -user
- 7.1.11 discovery uses the benchmark mount filter and path exclusions
- 7.1.11 sticky bit set per directory, file fix no longer touches files
- 7.1.12 unowned file search runs per mount with pruned paths
- 7.1.12 discovery fails on an invalid exclude expression
- 7.1.13 named PATCH, adjust removes SGID with SUID
- 7.2.2 empty-password lock loops over each account, no home directories created
- 7.2.4-7.2.6 unused pwck pipe removed
- 7.2.7 duplicate group names read from the group database
- 7.2.8 missing home directories created for interactive users only
- 7.2.8 permissions and default ACLs skip missing home directories
- 7.2.8, 7.2.9 home directories set to / or empty skipped
- 7.2.9 dot file owner matched on the exact home directory
- 7.2.9 skipped when there are no interactive home directories
- 7.x WARNING task names renamed WARN
- NIST tags added: 1.8.6, 4.1.1, 4.1.2, 6.2.4.1, 6.2.4.8, 6.2.4.10
- automated/manual tags added from the benchmark
- check_mode: false on read-only discovery tasks
- loop_control labels removed
- task keys reordered, vars after the module
- prelim: procps installed for sysctl
- prelim: playbook user shadow lookup matches the exact user
- prelim: local account asserts skip suse16cis_sudoers_exclude_nopasswd_list users
- prelim: interactive users exclude shells ending in nologin or false and match whole names
- prelim: UID range read from /etc/login.defs, then /usr/etc/login.defs, with default fallback
- prelim: cron install tagged patch
- prelim: sshd config file touch keeps file times
- ansible_local replaced with ansible_facts['local']
- crypto policy module input check fixed
- crypto policy built from enabled CIS modules and present pmods, deduplicated
- mount option handlers keep the fstab source, type, dump and passno
- remount_tmp.yml aligned with AMAZON2023, tmp.mount started when inactive, busy warning fixed
- /tmp remount and tmp.mount errors no longer hidden
- auditd immutable check reads the kernel state
- auditd immutable rules change requests a reboot
- auditd -c written to 01-initialize.rules
- 98_auditd_exception rules exclude only the listed users
- route flush handlers use sysctl -w
- Grub update handler failures no longer hidden
- Restart rsyslog handler skipped in check mode without rsyslog
- Restart systemd-timesyncd handler added
- POST sysctl templates gated on procps, the SUSE package name
- POST initrd rebuilt when its sysctl files differ, with suse16cis_disruption_high
- IPv6 sysctl templates skipped when the kernel has no IPv6
- router sysctl keys skipped when suse16cis_is_router
- journald SystemKeepFree 500M and RuntimeKeepFree 50M
- GDM banner apostrophes escaped
- audit content removed before copy, archive or get_url
- audit summaries report not run in check mode
- setup_audit, run_audit, audit_only, fetch_audit_output moved to defaults/main/audit.yml
- audit_run_heavy_tests added
- disruption_high, system_is_ec2, force_user, client toggles and log server vars passed to the audit
- dead vars removed: suse16cis_ipv4_required, suse16cis_sshd_weak_ciphers, suse16cis_default_zone, suse16cis_nis_server, suse16cis_nis_mask
- orphan templates removed: etc/motd.j2, modprobe.d/modprobe.conf.j2, journal-upload.conf.d/remote_upload.conf.j2
- unused suse16cis_journal_* upload vars removed
- unused registers removed
- update_audit_template no longer shadowed in vars/main.yml
- defaults comments: section headings and control IDs aligned to the benchmark
- community.crypto removed from meta and collections/requirements.yml
- molecule: audit fetch vars set as play vars
- GitHub Actions pinned to release tags, dependabot added
- actions/checkout to v7.0.1, actions.lock added
- README: AppArmor known issue removed, example audit updated
- README rendered from the canonical template
- dependabot target set to the benchmark line

## September 2026

- 1.3.1.2, 6.2.1.3, 6.2.1.4 GRUB_CMDLINE_LINUX edited in place; duplicate lines no longer corrupt /etc/default/grub
- 1.2.1.3 and 1.2.1.5 zypp settings set under [main] via ini_file
- 2.3.1.1 masking task moved from service to systemd module
- container discovery guarded against undefined virtualization_type
- 5.2.4 sudoers_exclude_nopasswd_list passed to the audit
- defaults split into defaults/main/main.yml and defaults/main/audit.yml
- prelim include_vars of audit.yml removed
- gitleaks pre-commit rev v8.30.1 -> v8.30.0
- 1.1.1.1, 1.1.1.3-1.1.1.6 install line written to 60-blacklist_fs-<module>.conf, overriding the vendor unblacklist
- 4.1.3 waits for firewalld to accept commands after starting it
- 4.1.5 adds lo to the loopback zone when it has no zone
- 5.1.1 sets permissions on sshd_config.d drop-ins and /usr/etc/ssh/sshd_config
- 5.1.5 banner.conf and 5.1.15 weak_macs.conf mode 0600
- 5.3.2.3.3 use_authtok set via pam-config, checked in the PAM files and reapplied after pam-config --update
- 4.1.5 lo zone gate uses rc 2; firewall-cmd prints no zone on stderr
- update vars with company_title: 'MindPoint Group - A Quantum Sky Company'
- suse16cis_tmp_svc defaults to auto - /tmp method discovered from tmp.mount
- tmp.mount enabled and unmasked when the systemd method is used
- README rendered from the canonical template
- remount_tmp handler switched from include_tasks to import_tasks

## August 2026 - QA findings remediation

- 1.3.1.3 and 1.3.1.4 rewritten, were AppArmor commands under SELinux control IDs
- suse16cis_gui now resolves, prelim_gnome_present was never registered
- section 1.8 renumbered to the benchmark, 1.8.3 screen lock implemented for the first time
- 1.7.4 pam_motd and 1.7.5 sshd banner content implemented, 1.7.6 now targets /etc/motd
- 2.4.1.7 now targets /etc/cron.yearly, 2.4.1.8 now targets /etc/cron.d
- 2.3.1.1 writes chrony pool/server config, confdir include and OPTIONS=-u chrony
- 2.3.1.1 also configures timesyncd when suse16cis_time_sync_tool is systemd-timesyncd
- 6.2.4.1-6.2.4.4 use the audit log directory, basename returned the log filename
- 5.4.2.1 and 5.4.1.5 awk expressions fixed, both were silent no-ops
- 1.2.1.1 gpg key check was quoted as one word and always returned 127
- 5.4.3.3 no longer writes a literal #\1 over every umask line, and skips 5.4.3.4's file
- 3.1.2 wireless discovery uses shell for the glob, print0 for xargs, /bin/false for modprobe
- 2.1.21 exim4 loop was nested inside the module args
- sudoers drop-in renamed to CIS_defaults, a dot in the name made sudo ignore it, visudo validate added
- 5.1.4 drop-in path was sshd_config.s, 5.1.17 was max_startups.cong
- 6.1.1.6 targeted /etc/systemd/journal.conf
- 6.1.3.1 uses zypper log paths, was /var/log/apt
- 5.4.1.2 set password_expire_max from pass_min_days
- 7.1.11 xargs -r, 7.1.12 find exclusions moved after the path
- 7.2.6 referenced an undefined register
- handlers: auditd reload condition was always true, immutable fact never fired
- 1.6.5 weak MAC subpolicy now -*-128* -HMAC-SHA1
- 2.1.20 removes xwayland, 2.2.2 removes openldap2_6-client, 5.1.15 adds umac-128-etm
- 5.1.6 crypto subpolicy was gated on rule 5.1.4
- 6.3.3 aide.conf path is now suse16cis_aide_conf_file and skips if absent
- 1.3.1.6 adds .autorelabel and the reboot flag
- 12 modifying blocks were tagged neither patch nor audit
- 4.1.5 and 4.1.6 were tagged audit while changing permanent firewalld state
- 6.2.4.x discovery tasks gained the level tags their consumers use
- prelim pwquality directory task was untagged and skipped by any --tags run
- 1.2.1.3 was tagged level1, benchmark is level2
- duplicate crypto-policy assert removed from main.yml
- rule toggles 1.2.1.5, 5.1.24, 6.1.2.9 and 6.3.3 enabled, the rest documented
- suse16cis_desktop_required removed, it drove a control not in this benchmark
- 3 dead templates removed, 1 was zero-byte
- meta declares openSUSE, actions/checkout to v7.0.0

## August 2026 - QA pass fixes and molecule standardization

- section 1.8 import gated on gdm, not the Debian gdm3
- suse16cis_gui emitted unquoted in the audit bridge template
- tasks/remount_tmp.yml rewritten as listen handlers, reboot warning no longer always fires
- 7.1.13 find -perm expression corrected, was returning nothing
- 6.1.2.8 subtask titles and stray 6.2.3.7 control ID corrected
- goss binary moved to krameff v0.5.0 with new checksums
- crypto policy handler guarded against a missing .stdout
- bracket notation updated
- CONTRIBUTING.md and README Contributing section added
- molecule: default scenario standardized to the SUSE15-CIS convention
- molecule: prepare.yml added for CIS runtime packages and SSH host keys
- molecule: audit fetch vars forced via set_fact above vars/audit.yml precedence
- molecule: suse16cis_disruption_high false on localhost and wsl
- molecule: README_Molecule_QuickStart.md added

## July 2026 - QA pass fixes

### Fixed

- Added copyright_year: '2026' to defaults/main.yml
- tasks/prelim.yml: renamed "Gather the package facts" to include PRELIM | prefix for naming consistency
- tasks/section_6/cis_6.1.1.x.yml: added set -o pipefail and failed_when: false to two audit-only
  grep | wc -l shell tasks (6.1.1.7) to ensure correct exit code handling when grep finds no matches
- Cross-repo (SUSE16-CIS-Audit): corrected suse16cis_legacy_boot from true to false to match
  remediation default (prevents audit testing BIOS boot controls on UEFI systems)

## June 2026 - QA pass fixes

### Fixed

- tasks/section_1/cis_1.8.x.yml: 1.8.4-1.8.7 template misalignment — controls had templates shifted one position forward
  - 1.8.4 (automount) now deploys `00-media-automount.j2` and `00-automount_lock.j2` (was deploying screensaver template)
  - 1.8.5 (autorun-never) now deploys `00-media-autorun.j2` and `00-autorun_lock.j2` with conf file (was deploying screensaver lock only)
  - 1.8.6 (XDMCP) now uses lineinfile on `/etc/gdm/custom.conf` to disable Enable=true (was deploying automount dconf template)
  - 1.8.7 (Xwayland) now uses lineinfile on `/etc/gdm/custom.conf` to set WaylandEnable=false (was deploying automount lock template)
- Removed 7 orphaned templates with no task references: modprobe.conf.j2, crypt_audit_procs.conf.j2, NO-SSHETM.pmod.j2, rsyslog.d/log_server.conf.j2, chrony.d/pool.conf.j2, chrony.d/server.conf.j2, timesyncd.conf.d/60-timesyncd.conf.j2
- README.md: removed stale `python-def` and `libselinux-python` dependencies; replaced with `python3`

## v1.0.0 - 2026-06-11

Initial release. There is no prior SUSE 16 CIS remediation or audit content in this lineage.

### Added

- **Private-SUSE16-CIS** — Ansible remediation role for all **336** benchmark controls (sections 1–7)
- **SUSE16-CIS-Audit** — matching Goss audit content
- **SUSE16-CIS/** — public-role mirror in this monorepo (source for a separate Galaxy repo cut later)
- Rule toggles, `lockdown_audit.yml.j2`, and audit vars aligned to the benchmark JSON
- `--benchmark suse16` support in repo validators; `run_all_checks.sh` integration
- Molecule scenarios: `default`, `localhost`, `wsl` — **`molecule test -s default` passes** (converge, idempotence, verify)
- Container exclusions via `vars/is_container.yml` (no Dockerfile stubs for missing OS paths); `create_benchmark_facts: false` in containers (compliance-facts timestamp is expected on bare metal when facts are enabled)

### Platform notes

- Section **1.3.1** benchmark IDs reference SELinux; remediation and audit implement **AppArmor** on SUSE (documented in role README)

### Release layout

- Development stays in this **Ansible-lockdown monorepo** for approximately three months
- A separate **ansible-lockdown/SUSE16-CIS** public repository will be created from the monorepo mirror when ready for Galaxy release
