# OSPF Basics Lab

[![Open in GitHub Codespaces](../.github/images/open-in-codespaces.svg)](https://codespaces.new/ciscoittech/containerlab-free-labs?devcontainer_path=ospf-basics/.devcontainer/devcontainer.json)

**Difficulty**: ⭐⭐ Beginner
**Estimated Time**: 45 minutes
**Prerequisites**: Basic networking knowledge

## Lab Objectives

Learn OSPF (Open Shortest Path First) fundamentals with a simple 3-router topology:

- ✅ OSPF neighbor adjacency formation
- ✅ OSPF single-area (Area 0) configuration
- ✅ OSPF route advertisement and learning
- ✅ DR/BDR election on broadcast networks
- ✅ Basic OSPF troubleshooting commands

## Topology

```
           10.0.1.0/24              10.0.3.0/24
    r1 ─────────────── r2 ───────────────── r3
     │                                      │
     └──────────────────────────────────────┘
               10.0.2.0/24

r3 also has a "simulated LAN": 192.168.100.0/24
```

### Router Details

| Router | Router ID | Interfaces |
|--------|-----------|------------|
| r1     | 1.1.1.1   | eth1: 10.0.1.1/24, eth2: 10.0.2.1/24 |
| r2     | 2.2.2.2   | eth1: 10.0.1.2/24, eth2: 10.0.3.2/24 |
| r3     | 3.3.3.3   | eth1: 10.0.2.3/24, eth2: 10.0.3.3/24, lo: 192.168.100.1/32   |

## Quick Start

### Option 1: VS Code Devcontainer (Recommended)

```bash
cd ospf-basics
code .
# Click "Reopen in Container" when prompted
```

Once inside the devcontainer:
```bash
./scripts/deploy.sh
./scripts/validate.sh
```

### Option 2: Local Deployment

**Prerequisites**: Docker and [containerlab](https://containerlab.dev/install/) installed.

**Step 1 — Build the `frr-ssh` image (one-time).** The topology uses `image: frr-ssh:latest`, a
local image that isn't on any registry, so `containerlab deploy` fails until you build it. Run
from the repository root:

```bash
./build-frr-ssh.sh

# Confirm it exists
docker image ls frr-ssh
```

The image is built on the multi-arch `quay.io/frrouting/frr:10.4.4`, so it runs natively on
x86_64 and Apple Silicon. You only need to rebuild if `build-frr-ssh.sh` changes.

**Step 2 — Deploy the lab:**

```bash
cd ospf-basics
sudo containerlab deploy -t topology.clab.yml

# Access router CLI
docker exec -it clab-ospf-basics-r1 vtysh

# Run validation
./scripts/validate.sh

# Cleanup
sudo containerlab destroy -t topology.clab.yml
```

## Accessing Lab Devices

✨ **NEW**: This lab now uses custom FRR SSH image for direct SSH access to routers!
(Build it first with `./build-frr-ssh.sh` — see [Local Deployment](#option-2-local-deployment).)

### SSH Access to Routers (Recommended)

Each router has SSH enabled on a unique host port:

| Router | SSH Port | SSH Command |
|--------|----------|-------------|
| **r1** | 2221 | `ssh -p 2221 admin@localhost` |
| **r2** | 2222 | `ssh -p 2222 admin@localhost` |
| **r3** | 2223 | `ssh -p 2223 admin@localhost` |

**Credentials** (password `cisco` for both):
- `admin` — lands directly in the router CLI (vtysh), no need to type `vtysh`
- `labshell` — plain bash shell, for `scp`, VS Code Remote-SSH, or Linux-level work

**Example - SSH to r1**:
```bash
ssh -p 2221 admin@localhost
# Password: cisco

r1# show ip ospf neighbor
r1# show ip route
```

**Run a single command over SSH**:
```bash
ssh -p 2221 admin@localhost "show ip ospf neighbor"
```

### Alternative: Docker Exec Access

**Interactive mode** (Cisco-like CLI):
```bash
docker exec -it clab-ospf-basics-r1 vtysh
```

**Run single command**:
```bash
docker exec clab-ospf-basics-r1 vtysh -c "show ip ospf neighbor"
```

**Access bash shell** (for debugging):
```bash
docker exec -it clab-ospf-basics-r1 bash
```

### Common Commands

| Task | Command (via SSH) |
|------|-------------------|
| Check OSPF neighbors | `ssh -p 2221 admin@localhost "show ip ospf neighbor"` |
| View OSPF routes | `ssh -p 2221 admin@localhost "show ip route ospf"` |
| Check OSPF database | `ssh -p 2221 admin@localhost "show ip ospf database"` |
| View routing table | `ssh -p 2221 admin@localhost "show ip route"` |
| Show configuration | `ssh -p 2221 admin@localhost "show run"` |

Swap the port (2222, 2223) to target r2 or r3.

## Lab Exercises

### Exercise 1: Verify OSPF Neighbors

Access r1 and check OSPF neighbors:

```bash
docker exec -it clab-ospf-basics-r1 vtysh
```

Inside vtysh:
```
show ip ospf neighbor
```

**Expected Output**: You should see 2 neighbors (r2 and r3) in **Full** state.

**Questions**:
- What is the DR (Designated Router) for network 10.0.1.0/24?
- Why does OSPF need a DR on broadcast networks?

### Exercise 2: View OSPF Routes

Check the routing table on r1:

```
show ip route ospf
```

**Expected Output**: Routes to 10.0.3.0/24 and 192.168.100.0/24 learned via OSPF.

**Questions**:
- What is the cost to reach 192.168.100.0/24 from r1?
- How does OSPF calculate the cost?

### Exercise 3: View OSPF Database

Check the OSPF Link State Database:

```
show ip ospf database
```

**Expected Output**: LSAs (Link State Advertisements) from all 3 routers.

**Questions**:
- How many Router LSAs do you see?
- What is an LSA Type 1?

### Exercise 4: Test Connectivity

From r1, ping the simulated LAN on r3:

```bash
docker exec clab-ospf-basics-r1 ping 192.168.100.1 -c 3
```

**Expected Output**: Successful pings.

**Questions**:
- Trace the path packets take from r1 to 192.168.100.1
- What would happen if the link between r1 and r2 failed?

### Exercise 5: Break Something (Troubleshooting)

On r2, shutdown OSPF on interface eth1:

```bash
docker exec -it clab-ospf-basics-r2 vtysh
```

```
configure terminal
interface eth1
 no ip ospf area 0
end
```

Now check r1's OSPF neighbors again:

```bash
docker exec -it clab-ospf-basics-r1 vtysh -c "show ip ospf neighbor"
```

**Expected**: r2 should be missing from r1's neighbor table.

**Fix it**: Re-enable OSPF on r2's eth1:

```
configure terminal
interface eth1
 ip ospf area 0
end
```

## Validation Tests

Run automated validation:

```bash
./scripts/validate.sh
```

**Expected Results**: 6/6 tests passed

Tests verify:
1. r1 has 2 OSPF neighbors in Full state
2. r2 has 2 OSPF neighbors in Full state
3. r3 has 2 OSPF neighbors in Full state
4. r1 learned route to 192.168.100.0/24
5. r2 learned route to 192.168.100.0/24
6. Connectivity test (r1 can ping 192.168.100.1)

## Key OSPF Commands

| Command | Description |
|---------|-------------|
| `show ip ospf neighbor` | View OSPF neighbors and their states |
| `show ip ospf interface` | View OSPF-enabled interfaces |
| `show ip ospf database` | View OSPF Link State Database (LSDB) |
| `show ip route ospf` | View only OSPF routes |
| `show ip ospf border-routers` | View ABRs (Area Border Routers) |

## Common Issues

### Deploy fails: `frr-ssh:latest` image not found

**Cause**: The custom image hasn't been built on this machine. It is local-only and can't be pulled.

**Fix**: From the repository root run `./build-frr-ssh.sh`, then redeploy.

### OSPF neighbors stuck in Init/2-Way

**Possible causes**:
- MTU mismatch
- Hello/Dead interval mismatch
- Network type mismatch (broadcast vs point-to-point)

**Check**:
```
show ip ospf interface eth1
```

### Routes not appearing

**Possible causes**:
- Interface not in OSPF area
- Interface is passive

**Check**:
```
show ip ospf interface
show running-config
```

---

## Try with Damira AI

Stuck on this lab? [Damira AI](https://damiraai.com) can help. Try these prompts (free, no credit card):

- "My OSPF neighbor is stuck in Init state. Here's my show ip ospf neighbor output: [paste]"
- "R1 has a Full adjacency with R2 but R3 shows no OSPF neighbors. What should I check?"
- "What's the difference between OSPF network types broadcast and point-to-point?"
- "Why would an OSPF neighbor get stuck in Exstart?"

---

## Troubleshooting Exercises

Practice diagnosing and fixing real issues:

### Exercise 1: Passive Interface

**Break it:** `docker exec -it clab-ospf-basics-r2 vtysh -c "conf t" -c "router ospf" -c "passive-interface eth1"`

**Symptom:** r1 loses its OSPF adjacency with r2 (r2 stops sending hellos on 10.0.1.0/24); the neighbor disappears from `show ip ospf neighbor` once the dead interval expires

**Fix it:** Diagnose why r1 no longer sees r2 (hint: `show ip ospf interface eth1` on r2) and restore the adjacency

**Verify:** `docker exec clab-ospf-basics-r1 vtysh -c "show ip ospf neighbor"` shows r2 in Full state

### Exercise 2: Change Area ID

**Break it:** On r3, change the OSPF area from 0 to 1 on all interfaces

**Symptom:** r3's adjacencies drop; r1 and r2 can no longer reach 192.168.100.0/24

**Fix it:** Understand why mismatched area IDs prevent adjacency and correct the config

**Verify:** `docker exec clab-ospf-basics-r1 vtysh -c "show ip route ospf"` shows 192.168.100.0/24

### Exercise 3: Wrong Hello Timer

**Break it:** `docker exec -it clab-ospf-basics-r1 vtysh -c "conf t" -c "interface eth1" -c "ip ospf hello-interval 5"`

**Symptom:** The r1-r2 adjacency drops after the dead interval expires because hello/dead timers no longer match

**Fix it:** Identify the timer mismatch and restore the default hello interval

**Verify:** `docker exec clab-ospf-basics-r1 vtysh -c "show ip ospf neighbor"` shows r2 back in Full state

---

## Cleanup

```bash
./scripts/cleanup.sh
```

Or manually:
```bash
sudo containerlab destroy -t topology.clab.yml
```

## Next Steps

After completing this lab, try:
- **BGP eBGP Basics** - Learn internet routing with BGP
- **Linux Network Namespaces** - Understand container networking fundamentals

## Resources

- [OSPF RFC 2328](https://www.rfc-editor.org/rfc/rfc2328)
- [FRRouting OSPF Documentation](https://docs.frrouting.org/en/latest/ospfd.html)
- [Containerlab Documentation](https://containerlab.dev/)
