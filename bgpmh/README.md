# Lab: BGP — multihoming, routing policy and route leaks

BGP lab using Containerlab and FRR: an enterprise with two border routers and two Internet providers. eBGP and iBGP sessions, prefix origination, export policy, inbound and outbound traffic engineering, and protection of a customer session.

## Topology

5 routers (R11, R12, R2, R3, R4) in four autonomous systems, and 4 end hosts (H11, H12, H31, S41):

```
 H11 ── R11 ─────────── R2 ────── R4 ── S41
         │   AS 100      ┊ AS 200     AS 400
 H12 ── R12 ─────────── R3 ── H31
                         AS 300
```

**Autonomous Systems:**

- AS 100, Nobank: R11 (loopback 1.1.1.1/32) and R12 (loopback 1.1.1.2/32), an enterprise with two LANs (H11, H12) — **your network**
- AS 200, FastNet: R2 (ISP 1), loopback 2.2.2.2/32, own prefix `192.168.120.0/24`
- AS 300, SlowNet: R3 (ISP 2), loopback 3.3.3.3/32, user LAN (H31)
- AS 400, Datastor: R4 (content provider), loopback 4.4.4.4/32, server LAN (S41)

**Addressing:**

- Nobank's block `192.168.110.0/24`: LANs `192.168.110.64/26` (H11 .100, gateway R11 eth1 .65) and `192.168.110.192/26` (H12 .200, gateway R12 eth1 .193)
- SlowNet user LAN: `192.168.130.0/24` (H31 .31, gateway R3 eth3 .1)
- Server LAN: `192.168.140.0/24` (S41 .41, gateway R4 eth1 .1)
- Link inside AS 100: `10.0.1.0/30` (R11–R12)
- Inter-AS links: `10.0.12.0/30` (R11–R2), `10.0.13.0/30` (R12–R3), `10.0.23.0/30` (R2–R3), `10.0.24.0/30` (R2–R4)

FastNet, SlowNet and Datastor are fully configured and belong to other companies. R11 and R12 come with interface addresses and OSPF between them; all BGP configuration of Nobank is done by the students. The hosts have a default route to their router.

## Files

| File | Description |
|---|---|
| `bgpmh.clab.yml` | Containerlab topology definition |
| `daemons`, `vtysh.conf` | FRR daemon config (bgpd and ospfd enabled) |
| `R11.conf`, `R12.conf` | Initial configs of your routers (interfaces, loopbacks, OSPF) |
| `R2.conf`, `R3.conf`, `R4.conf` | Configs of the other networks (do not edit) |

## Getting the Lab

Check whether a copy of the repository already exists on the VM:

```bash
ls -d ~/EINTE-labs/.git
```

**Case A, the path is printed (repository already there):**

```bash
cd ~/EINTE-labs
git fetch
git merge --no-edit origin/lab2-bgpmh
```

**Case B, "No such file or directory" (no repository yet):**

```bash
cd ~
git clone https://github.com/iplabs-it/EINTE-labs.git
cd EINTE-labs
git merge --no-edit origin/lab2-bgpmh
```

## Usage

```bash
cd ~/EINTE-labs/bgpmh
containerlab deploy
docker exec -it clab-bgpmh-R11 vtysh
```

Checkpoint after each task and package at the end:

```bash
bash ~/EINTE-labs/common/checkpoint.sh task1
bash ~/EINTE-labs/common/package_submission.sh bgpmh
```

When done:

```bash
containerlab destroy
```
