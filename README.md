# ASA Firewall Lab: Block a PC from a Website

A Cisco Packet Tracer lab using an ASA 5505 firewall. I blocked one PC from a web server with an access list, fixed a web timeout, then restored access.

## Skills practiced
- Cisco ASA basic configuration (interfaces, security levels)
- Access lists (`access-list`, `access-group`)
- Inspection policies (`class-map`, `policy-map`, `service-policy`)
- Troubleshooting with ping, `ipconfig`, `show run` and `show access-list`

## Network layout

| Device | IP address | Gateway |
|---|---|---|
| PC1 | 192.168.1.10 | 192.168.1.1 |
| PC2 | 192.168.1.11 | 192.168.1.1 |
| Server | 203.0.113.10 | 203.0.113.1 |

- Both PCs connect to a 2960 switch, which connects to ASA port **Ethernet0/1** (inside)
- The server connects to ASA port **Ethernet0/0** (outside)

## Steps

### 1. Set the firewall's outside IP
```
enable
configure terminal
interface vlan 2
 ip address 203.0.113.1 255.255.255.0
 exit
```

### 2. Fix the web page timing out
The page timed out at first. I confirmed the firewall could ping the server and PC1, and checked the gateways and HTTP service. Then I added web inspection and the page loaded.
```
class-map inspection_default
 match default-inspection-traffic
 exit
policy-map global_policy
 class inspection_default
  inspect http
  exit
 exit
service-policy global_policy global
```

### 3. Block PC2 from the website
```
access-list RULES extended deny tcp host 192.168.1.11 host 203.0.113.10 eq www
access-list RULES extended permit ip any any
access-group RULES in interface inside
```
The block rule goes first, then the allow-everything rule, because rules are checked in order.

### 4. Fix PC1 timing out
PC1 timed out as well. `show access-list` showed the rules matching correctly, so I added a rule to let the server's replies back in:
```
access-list BACK extended permit tcp host 203.0.113.10 any
access-group BACK in interface outside
```
Result: PC1 loaded the page and PC2 was blocked.

### 5. Restore PC2's access and save
```
no access-group RULES in interface inside
end
write memory
```

## Testing
- Opened `203.0.113.10` in the web browser on each PC
- Pinged from the ASA to the server and to PC1
- Used `ipconfig` on the PC and server to check addresses and gateways
- Used `show access-list` to see how many times each rule was hit

## Permit rules vs. service-policy
- **Permit and deny (access list):** decides who is allowed through
- **Service-policy with inspect:** tells the firewall what traffic to watch and track so replies can come back

## What I learned
- Rule order matters in an access list
- Firewalls need to track traffic so replies can return
- Checking after each step makes problems easier to find
- Hit counts on `show access-list` show which rule traffic is matching

## Note
The `BACK` rule was a lab workaround and is wider than I would use on a real network.

## Files
- `.pkt`: the Packet Tracer lab
- Step-by-step guide (PDF/Word)
- Project overview and interview notes (PDF/Word)
