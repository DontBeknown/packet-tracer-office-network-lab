# Junior Network Engineer Lab

A Cisco Packet Tracer lab that simulates a small office onboarding a new team. The team needs access to the existing internal web portal, and current staff need to keep using it while the network changes. The lab walks through building a working baseline, adding the team on a separate VLAN, verifying both teams' access, and diagnosing a simulated portal outage.

![Packet Tracer topology showing router R1 connected to SW1 and SW2, with Portal-Server on SW1 and Staff-PC and New-PC on SW2](New_Team.png)

*Expanded office topology with the new team PC connected to SW2.*

## The real-world problem

A small office can add people before it adds network equipment. In this scenario, the existing switches and router have capacity for the new team, so the office can reuse the same hardware and cabling. VLANs give each team its own local network, while the router lets the new team reach the shared portal. DHCP supplies new devices with an address, gateway, and DNS settings automatically, reducing manual setup and address mistakes.

The change also touches links that existing staff use. Testing the staff portal before and after the rollout helps detect a regression, and keeping a baseline gives the engineer a way to get back to a known configuration. The outage exercise shows how a single switch-port assignment can affect one team while the same application still works for another. Checking the path from the affected computer helps narrow the problem before changing anything.

## Open the lab

Install Cisco Packet Tracer, then use **File → Open** to open a snapshot in the **Logical** workspace. Use **Realtime** mode for the checks in this guide. [Cisco Packet Tracer downloads](https://www.netacad.com/resources/lab-downloads)

| File | What it contains |
| --- | --- |
| [01-office-baseline.pkt](01-office-baseline.pkt) | The existing office with R1, SW1, SW2, Staff-PC, and Portal-Server on the VLAN 10 design. Open this to reproduce the rollout. |
| [02-new-team.pkt](02-new-team.pkt) | The expanded office with New-PC and the VLAN 20 design. Open this to review the topology, run the acceptance checks, or start the outage exercise. |
| [New_Team.png](New_Team.png) | The Packet Tracer screenshot of the expanded topology. |

To build the lab from scratch, start with **File → New** and follow the baseline steps below. To practice a change or outage with the supplied snapshots, use **File → Save As** to make a working copy before editing. The checks in this guide describe the expected results. Record your own observations as you work.

## Network design

R1 is a Cisco 2911 router. SW1 and SW2 are Cisco 2960-24TT switches. A switch **access port** puts an end device in a single VLAN. An **802.1Q trunk** carries traffic for multiple VLANs over one link. R1 uses a logical **subinterface** for each VLAN on its shared physical link to SW1. Each subinterface provides the default gateway for its subnet. [Cisco guide to inter-VLAN routing with an external router](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html)

### Port map

| Link | Ports | Cable | Purpose |
| --- | --- | --- | --- |
| R1 ↔ SW1 | R1 `Gi0/0` ↔ SW1 `Gi0/1` | Copper straight-through | Router trunk |
| SW1 ↔ SW2 | SW1 `Gi0/2` ↔ SW2 `Gi0/1` | Copper crossover | Inter-switch trunk |
| Portal-Server ↔ SW1 | Server `Fa0` ↔ SW1 `Fa0/2` | Copper straight-through | VLAN 10 access |
| Staff-PC ↔ SW2 | PC `Fa0` ↔ SW2 `Fa0/1` | Copper straight-through | VLAN 10 access |
| New-PC ↔ SW2 | PC `Fa0` ↔ SW2 `Fa0/2` | Copper straight-through | VLAN 20 access, added during the change |

### IPv4 addressing

Both subnets use a `/24` mask (`255.255.255.0`). VLAN 10 is named `STAFF` and uses `192.168.10.0/24`. VLAN 20 is named `NEW_TEAM` and uses `192.168.20.0/24`.

| Device or interface | VLAN | IPv4 address | Default gateway | DNS server |
| --- | --- | --- | --- | --- |
| R1 `Gi0/0.10` | 10 | `192.168.10.1` | — | — |
| Portal-Server | 10 | `192.168.10.10` static | `192.168.10.1` | — |
| Staff-PC | 10 | `192.168.10.11` static | `192.168.10.1` | `192.168.10.10` |
| R1 `Gi0/0.20` | 20 | `192.168.20.1` | — | — |
| New-PC | 20 | DHCP lease from `192.168.20.21` through `192.168.20.254` | `192.168.20.1` | `192.168.10.10` |

Portal-Server hosts the web page over HTTP and resolves `portal.office.test` to `192.168.10.10` using DNS. When New-PC opens the portal, its DNS query and web traffic travel from SW2 through SW1 to R1 in VLAN 20. R1 routes them into VLAN 10 and sends them back through SW1 to the server. The server uses R1 as its gateway for replies.

## 1. Build and verify the office baseline

1. Place and label R1, SW1, SW2, Staff-PC, and Portal-Server. Cable them using the port map. Add New-PC during the rollout in Step 2.
2. On both switches, create VLAN 10. Put each endpoint port into access mode and assign VLAN 10. Configure the uplink ports as trunks allowing VLAN 10. Open the **CLI** tab on each device and decline the initial setup dialog if it appears.

<details>
<summary>Baseline switch and router commands</summary>

**SW1**

```text
enable
configure terminal
hostname SW1
vlan 10
 name STAFF
 exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 10
 exit
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10
 exit
interface gigabitEthernet 0/2
 switchport mode trunk
 switchport trunk allowed vlan 10
end
```

**SW2**

```text
enable
configure terminal
hostname SW2
vlan 10
 name STAFF
 exit
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
 exit
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10
end
```

**R1**

```text
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 no shutdown
 exit
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
end
```

</details>

3. Enable R1's physical interface and configure `Gi0/0.10` as shown above. Use `show ip interface brief` on R1 to check that the subinterface is up. On the switches, use `show vlan brief` to check access-port membership and `show interfaces trunk` to check that the uplinks carry VLAN 10.
4. On Staff-PC and Portal-Server, use **Desktop → IP Configuration → Static** and enter the values in the addressing table.
5. On Portal-Server, turn on **Services → HTTP**. Under **Services → DNS**, turn on DNS and add an **A Record** for `portal.office.test` pointing to `192.168.10.10`. The default HTTP page is enough for the exercise.
6. From Staff-PC, run the four checks below. If a first ping attempt partially times out while the simulator learns Ethernet addresses, try it again. Record the results. If building from scratch, run `copy running-config startup-config` on the router and both switches, then save the workspace as `01-office-baseline.pkt`.

| Staff-PC check | Expected result |
| --- | --- |
| Command Prompt → `ping 192.168.10.1` | The staff gateway replies. |
| Command Prompt → `ping 192.168.10.10` | Portal-Server replies. |
| Web Browser → `http://192.168.10.10` | The portal loads by IP address. |
| Web Browser → `http://portal.office.test` | The portal loads by name, confirming DNS resolution and HTTP access. |

## 2. Roll out the new team

1. In a change ticket, record the request, the four staff pre-checks, the intended configuration, and the acceptance tests. A trunk allowed-list edit can interrupt staff access. If a staff check still fails after retrying, save the failed attempt separately, reopen the baseline, and rerun the checks. For a production change, the rollback plan would identify the device configurations to restore and who can authorize the rollback.
2. Save a working copy of the baseline. Connect New-PC to SW2 `Fa0/2`. Create VLAN 20 on both switches, set SW2 `Fa0/2` to access VLAN 20, and add VLAN 20 to each trunk in the port map. The `add` keyword preserves VLAN 10 on the trunks.
3. Configure R1's `Gi0/0.20` subinterface and the `NEW_TEAM` DHCP pool. Reserve addresses `.1` through `.20`, including the gateway at `.1`. Configure the pool to hand out the subnet mask, default gateway, and Portal-Server's DNS address.

<details>
<summary>VLAN 20 and DHCP commands</summary>

**SW1**

```text
enable
configure terminal
vlan 20
 name NEW_TEAM
 exit
interface gigabitEthernet 0/1
 switchport trunk allowed vlan add 20
 exit
interface gigabitEthernet 0/2
 switchport trunk allowed vlan add 20
end
```

**SW2**

```text
enable
configure terminal
vlan 20
 name NEW_TEAM
 exit
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
 exit
interface gigabitEthernet 0/1
 switchport trunk allowed vlan add 20
end
```

**R1**

```text
enable
configure terminal
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp pool NEW_TEAM
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.10
end
```

</details>

4. On New-PC, select **Desktop → IP Configuration → DHCP**. Confirm the lease, mask, gateway, and DNS settings against the addressing table. Ping `192.168.20.1` and `192.168.10.10`, then open `http://portal.office.test` in its Web Browser. For a missing lease, check SW2's port membership, both switches' trunk lists, and R1's subinterface. Use `show ip dhcp binding` on R1 to inspect issued leases.
5. Repeat the four baseline tests from Staff-PC. Record the observed results from both PCs in the change ticket. After the checks pass, save the running configuration on each network device and save the workspace. The supplied `02-new-team.pkt` is the expanded snapshot for this stage.

## 3. Diagnose a simulated outage

> **INC-001** — A user on the new team reports that the internal portal stopped loading. Someone on the staff team can still open it.

Save a separate copy of `02-new-team.pkt` as `03-incident.pkt`. Ask a practice partner to apply the fault in the expandable section, or apply it yourself for a solo exercise. Reproduce the symptom on New-PC and compare it with Staff-PC. Then check the dependencies in this order.

| Check | What it helps determine |
| --- | --- |
| Inspect the link and New-PC's IP configuration | Confirm the cable is up and the client has an address in the expected subnet. It may still display a lease from before the fault. |
| Ping `192.168.20.1` from New-PC | A failed gateway check points to the access port, VLAN 20 trunk path, or router subinterface. On SW2 use `show vlan brief` to compare `Fa0/2` with the port map. |
| Ping `192.168.10.10` and open `http://192.168.10.10` | Once the gateway responds, these checks test the path to the server and whether its web service responds by IP. |
| Open `http://portal.office.test` | If the IP URL works and the hostname fails, check New-PC's DNS setting and the A record on Portal-Server. |

<details>
<summary>Fault setup and repair</summary>

In the incident copy, move SW2 `Fa0/2` into VLAN 10. This puts New-PC on the staff VLAN and breaks access to its intended VLAN 20 gateway. Leave the trunk configuration and other ports as they are.

```text
enable
configure terminal
interface fastEthernet 0/2
 switchport access vlan 10
end
```

Collect the failed gateway check and the `show vlan brief` output before restoring the port. Return the port to VLAN 20 and check its membership again.

```text
configure terminal
interface fastEthernet 0/2
 switchport access vlan 20
end
show vlan brief
```

If needed, refresh New-PC's DHCP lease by reselecting DHCP in **IP Configuration**. Confirm that New-PC can ping its gateway and the portal server, then load the portal by name. Rerun the staff baseline checks. Once those pass, save the corrected configuration on SW2 and use **File → Save As** to create `04-incident-resolved.pkt`.

</details>

## 4. Hand over the change

Keep the change ticket and incident report with your lab results. Record the symptom, affected device, failed gateway test, switch port and VLAN shown by `show vlan brief`, repair, and recovery checks from both PCs. For a walkthrough, show the baseline first, explain how the new team reaches the portal, and then use the before-and-after evidence to explain why correcting one access port restored service.
