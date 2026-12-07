# How to install Ubuntu Server 26.04 LTS

1) Connect a ethernet cable to the MGMT port and connect a ethernet cable with internet access to the WAN port.
2) Boot the target machine from the USB/ISO and select Try or Install Ubuntu Server. ￼
3) Choose your Language and Keyboard layout (English is often preferred on servers to avoid terminal encoding issues). ￼
4) At Installation type, choose Ubuntu Server (minimized). ￼
5) Configure Network (DHCP or manual static IP/subnet/gateway/DNS) and Mirror (a nearby mirror can speed up package fetches). ￼
6) Set up Storage: choose Use an entire disk (optionally with LVM or LUKS encryption). ￼
7) Create your User profile (name, server hostname, username, password).
   - YOUR_ACCOUNT
8) Enable Install OpenSSH server for remote SSH access (you can also import SSH keys).
9) Skip extra featured snaps, then complete the install and Reboot after removing the USB media.
10) After rebooting, log in and configure an IP address (e.g., 192.168.5.1/24) for the MGMT port. 

11) ssh YOUR_ACCOUNT@192.168.5.1; mkdir ~/workspace
12) scp mighty_sg_dist_xxxxyyyy_zzzz.tar.gz YOUR_ACCOUNT@192.168.5.1:~/workspace
13) ssh YOUR_ACCOUNT@192.168.5.1; cd workspace

# How to install MightyBox S/W

```text
chyi@mightybox:~/workspace$ sudo ./Install.sh 
[sudo: authenticate] Password:         

  ==================================================
        MightyBox (Bridge/ADC/DDI) — Installer
  ==================================================

  Log file: /var/log/mightysg/mightysg_install.log

  [OK]  Existing configuration backed up: /usr/local/mightysg/config/virtsh_config_l3-ddi_20261130_154355.tar.gz
  [WARNING] mighty_sg is already installed at /usr/local/mightysg.
  Reinstall? This will remove the existing installation. (y/n): y
  [INFO] Removing existing installation.
  [OK]  mighty service stopped.
  [WARN] Default route missing after stopping services — restoring it now...


  ════════════════════════════════════════════════════
                 Factory Reset Option
  ════════════════════════════════════════════════════

  A factory reset installs as if this were a brand-new system.
  The previous configuration (interfaces, routes, firewall/ACL rules, etc.) will NOT be restored
  after the new package is extracted.

  Perform a factory reset? (yes/no): n

  [1/24] Installing system dependencies                      ✔
  [2/24] Extracting package files                            ✔
  [3/24] Seeding GeoIP database                              ✔
  [4/24] Installing VPP/DPDK packages                        ✔
  [5/24] Saving bootstrap network configuration              ✔
  [6/24] Configuring startup scripts                         ✔
  [7/24] Configuring log/PCAP retention timers               ✔
  [8/24] Configuring nginx reverse proxy                     ✔
  [9/24] Configuring redis server                            ✔
  [10/24] Disabling OS network managers                       ✔
  [11/24] Registering systemd service                         ✔
  [12/24] Installing VPP systemd wiring                       ✔
  [13/24] Restoring previous configuration (if any)           ✔
  [14/24] Setting network mode                                ✔
  [15/24] Creating L7 service accounts                        ✔
  [16/24] Seeding DNS Sinkhole block lists                    ✔
  [17/24] Preparing File Share Decoy sandbox                  ✔
  [18/24] Configuring Monit service                           ✔
  [19/24] Configuring time synchronization (chrony)           ✔
  [20/24] Disabling unattended OS upgrades                    ✔
  [21/24] Configuring serial console (RJ45 port)              ✔
  [22/24] Starting services                                   ✔
  [23/24] Resuming Monit supervision                          ✔
  [24/24] Creating mighty system user                         ✔
  [25/24] Recording installed version                         ✔
  [26/24] Recording installed build date                      ✔

  ════════════════════════════════════════════════════
               Management Port Configuration
  ════════════════════════════════════════════════════

  Saved management port configuration:
  ┌─ Summary ─────────────────────────────────────────
  │  Interface : enp1s0
  │  IP        : 192.168.5.1
  │  Mask      : 255.255.255.0
  └───────────────────────────────────────────────────

  Use this configuration? (yes/no): y

  [OK]  Network configured: enp1s0  192.168.5.1/24

  ════════════════════════════════════════════════════
     VPP / Kernel Mode Selection
    Kernel mode: XDP & standard Linux stack (default).
    VPP mode: DPDK-accelerated packet processing.
    (Switchable later without reinstalling: 'mightyboot set-mode vpp|kernel')
  ════════════════════════════════════════════════════

  Start in Kernel mode? (Y/n): y

  [OK]  Kernel mode selected. VPP/DPDK remain installed but inactive
  [OK]  (vpp.service will not start) — switch anytime with:
         sudo /usr/local/mightysg/systemd/mightyboot set-mode vpp

  ════════════════════════════════════════════════════
     Network Mode Selection
    Current: L3 Server DDI (l3-ddi)
    1) L2 Bridge DDoS Mitigator           — transparent L2 bridge DDoS mitigator
    2) L2 Bridge DDI                      — L2 Bridge with DNS, DHCP and IPAM
    3) L4/L7 Load Balancer + AI Gateway  — routed load balancer and AI Gateway with DDoS mitigation
    4) L3 Server DDI                      — DNS, DHCP and IPAM server on its own addresses
    5) L3 Router DDI                      — inline router with DNS, DHCP, IPAM and DDoS mitigation
    (Switchable later on the System page or with 'system network-mode set <mode>')
  ════════════════════════════════════════════════════

  Select network mode [1-5] (default 1): 3    //You can select the mode you want here.
  [OK]  L3 Server DDI selected.

  ════════════════════════════════════════════════════
     Account Passwords
    Web UI administrator : admin
    CLI account          : mighty
    Strong password: 8+ characters with upper-case, lower-case,
    digit and special character, not containing the account name.
  ════════════════════════════════════════════════════

  Set or change the account passwords now? (y/N): n
  [OK]  Account passwords kept.

  ✔ Installation complete!
  Installed at : /usr/local/mightysg
  Service      : systemctl status mighty
  Web UI       : admin (password unchanged; on a new box: admin)
  Account      : mighty (existing account kept — password unchanged)
                 → Auto-login to virtsh CLI is configured.
  Log          : /var/log/mightysg/mightysg_install.log
  ==================================================

  Reboot now to apply all changes? (y/n): y
  Rebooting...
chyi@mightybox:~/workspace$ Connection to 192.168.5.1 closed by remote host.
Connection to 192.168.5.1 closed.
```

# How to login to MightyBox
1) webUI
```
http://192.168.5.1:8080		//MGMT port
   - default webUI id/password: admin/admin
```

2) ssh
```
$ ssh mighty@192.168.5.1
   - default password: mighty!

chyi@earth:~$ ssh mighty@192.168.5.1
mighty@192.168.5.1's password:
┌──────────────────────────────────────────────────────┐
│            Welcome to Mighty Security Box!           │
└──────────────────────────────────────────────────────┘
mightybox# ?

Available commands:
  show               Display information
  enable             Enter privileged mode
  help               Show available commands (same as ?)
  exit               Close shell
mightybox# enable
Password: ******     //default: enable
mightybox(en)# ?

Available commands:
  show               Display information
  interface          Network interface configuration
  vrrp               VRRP cluster configuration
  route              Routing table management
  firewall           Firewall rule management
  dns-sinkhole       DNS Sinkhole: block malicious domains in LAN DNS queries
  dns-server         DNS Server: the box answers for your own zones on its WAN address
  ipam               IPAM: LAN devices, DHCP Server / Snooping, Static IP, device blocking
  honeypot           Honeypot: decoy IPs that catch scanning or infected LAN devices
  detector           DDoS detection engine control (start/stop/restart)
  mitigate           Unban DDoS-mitigated victims/sources
  system             System operations
  write              Commit staged changes to the system
  clear              Discard staged changes
  exit               Return to view mode
mightybox(en)#
                show          Display information
                interface     Network interface configuration
                vrrp          VRRP cluster configuration
                route         Routing table management
                firewall      Firewall rule management
                dns-sinkhole  DNS Sinkhole: block malicious domains in LAN DNS queries
```
