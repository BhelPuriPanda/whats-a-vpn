# Building My Own VPN with WireGuard on Azure
 
A journal of how I set up a personal VPN: a small Ubuntu server on Azure, a WireGuard tunnel, and my Windows laptop as the client. I wrote this while doing it, mistakes included, so the next person (or future me) can follow along.
 
## Why I did this
 
My college LAN blocks some sites I need for projects, GitLab included. I'm also curious how a VPN actually works under the hood, and renting a commercial one teaches you nothing. I had Azure credits from the GitHub Student Developer Pack, so I decided to build one myself.
 
By the end I had a tunnel from my Windows PC to a server I control, and my public IP showed the server's address instead of my own.
 
## How it works
 
```mermaid
sequenceDiagram
    participant PC as Windows PC (10.8.0.2)
    participant VM as Azure VM (10.8.0.1)
    participant Web as Website
    PC->>VM: Encrypted UDP to VM public IP, port 443
    Note over VM: Decrypt, check peer key and AllowedIPs
    Note over VM: ip_forward plus MASQUERADE rewrites the source
    VM->>Web: Request (source is the VM public IP)
    Web-->>VM: Reply
    Note over VM: NAT maps the reply back to 10.8.0.2
    VM-->>PC: Encrypted reply
```
 
What each side can see:
 
| Who | Sees |
|---|---|
| Local network (college LAN) | Encrypted UDP traffic to the VM, plus how much data and when. Not the sites I visit. |
| Website | A request coming from the Azure VM, not from me. |
| Azure | Traffic leaving the VM. I'm shifting trust from the LAN to my cloud provider. |
 
This is a privacy tool, not an anonymity tool. If I'm logged into an account, the site still knows it's me.
 
## What I used
 
- Azure for Students subscription (via the GitHub Student Developer Pack)
- Ubuntu Server 24.04 LTS VM, size Standard B2ats v2, region Central India
- WireGuard on the server and the WireGuard app on Windows
- PowerShell and OpenSSH on Windows to reach the server
 
## The journal
 
### 1. Creating the VM
 
I created the VM from the Azure portal with SSH key authentication (made with `ssh-keygen -t ed25519` in PowerShell).
 
**First problem:** the deployment failed with `RequestDisallowedByAzure`. Azure for Students has a policy that only allows a short list of regions. The fix was to pick a region from the allowed list. Central India worked, and it's also the closest to me, which keeps latency low.
 
I also had to try different VM sizes, because the cheapest ones aren't available in every region. B2ats v2 was available and is plenty for a personal VPN.
 
### 2. The static IP confusion
 
I wanted a static public IP so the client config wouldn't break after a restart. I spent a while hunting for the setting. Two things I learned:
 
- The VM's own **Configuration** page is for VM settings. The IP is a separate resource (the public IP), and you reach it by clicking the IP address on the VM's overview page.
- VMs deployed in an availability zone get a **Standard SKU** public IP, which is always static, so there was nothing to change.
 
### 3. Opening the VPN port
 
In the VM's **Network settings**, I added an inbound rule:
 
| Field | Value |
|---|---|
| Protocol | UDP |
| Destination port | 443 |
| Action | Allow |
| Name | wireguard |
 
I chose 443 instead of WireGuard's default 51820 because networks that restrict traffic often leave 443 open. WireGuard only uses UDP, so the protocol has to be UDP, not TCP. Azure has two firewall layers (the network security group and the VM's own firewall), and the port has to be open in the Azure one.
 
### 4. Connecting over SSH
 
```powershell
ssh azureuser@<VM_PUBLIC_IP>
```
 
Everything after this runs on the VM, not on my PC.
 
### 5. Installing WireGuard and generating keys
 
```bash
sudo apt update
sudo apt install -y wireguard
sudo -i
cd /etc/wireguard
umask 077
wg genkey | tee server_private.key | wg pubkey > server_public.key
wg genkey | tee client_private.key | wg pubkey > client_public.key
```
 
How the keys work: each side keeps its own private key secret and hands the other side its public key. There are no passwords or certificates. The server trusts my laptop only because it knows my laptop's public key.
 
**Mistake I made:** I ran `cd /etc/wireguard` *after* generating the keys, so the key files ended up in `/root`. My config-writing command then used `cat server_private.key`, found nothing, and wrote a config with empty key fields. The error messages were the clue (`No such file or directory`). The fix:
 
```bash
mv /root/*.key /etc/wireguard/
chmod 600 /etc/wireguard/*.key
```
 
Lesson: always `cd` into the right folder *before* generating files.
 
### 6. The server config
 
Find the network interface name first (it was `eth0`):
 
```bash
ip route | grep default
```
 
Then `/etc/wireguard/wg0.conf`:
 
```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 443
PrivateKey = <server private key>
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
 
[Peer]
PublicKey = <client public key>
AllowedIPs = 10.8.0.2/32
```
 
What the pieces do:
 
- `Address = 10.8.0.1/24` gives the server an address inside the private VPN network. The server is `.1` and my PC is `.2`.
- `PostUp` and `PostDown` add and remove firewall rules when the tunnel starts and stops.
- The `FORWARD` rules let traffic pass through the VM.
- `MASQUERADE` rewrites outgoing packets so they appear to come from the VM's public IP, and remembers each connection so replies find their way back. It's the same NAT trick a home router uses.
- `AllowedIPs = 10.8.0.2/32` on the server side means that peer may only use that one tunnel address.
 
### 7. Turning the VM into a router
 
By default Linux drops any packet that isn't addressed to itself. A VPN server has to forward other people's packets, so I enabled IP forwarding and started the service:
 
```bash
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
sysctl -p
systemctl enable --now wg-quick@wg0
wg show
```
 
`enable` makes it start on every boot, and `--now` starts it immediately. `wg show` listed the interface `wg0`, port 443 and one peer, with no handshake yet because no client had connected.
 
### 8. The Windows client
 
I installed WireGuard for Windows, chose **Add empty tunnel**, replaced the auto-generated text with my own config, and saved it.
 
```ini
[Interface]
PrivateKey = <client private key>
Address = 10.8.0.2/24
DNS = 1.1.1.1
 
[Peer]
PublicKey = <server public key>
Endpoint = <VM_PUBLIC_IP>:443
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```
 
The lines worth understanding:
 
- `AllowedIPs = 0.0.0.0/0` on the client is a routing rule meaning "send all IPv4 traffic through the tunnel". With a narrower range like `10.8.0.0/24`, only that range would use the VPN (a split tunnel).
- `DNS = 1.1.1.1` sends DNS lookups through the tunnel too. Without it, lookups could leak to the local network and reveal which sites I visit.
- `PersistentKeepalive = 25` sends a small packet every 25 seconds so NAT devices don't forget the connection.
- The client's `[Peer]` holds the **server's** public key, and the server's `[Peer]` holds the **client's**. Mixing these up is an easy mistake.
 
### 9. It works
 
I activated the tunnel and verified two things:
 
1. `sudo wg show` on the server now showed a **latest handshake** and growing transfer counters.
2. whatismyip.com showed the VM's IP address instead of mine.
 
Seeing my IP change to the server's address was a very satisfying moment.
 
## Mistakes and lessons
 
| What went wrong | What I learned |
|---|---|
| Deployment blocked by `RequestDisallowedByAzure` | Student subscriptions only allow certain regions. Check the allowed list or just try another region. |
| Couldn't find the static IP setting | The IP is its own resource, separate from the VM. A Standard SKU IP is always static. |
| Keys generated in the wrong folder, so the config had empty keys | Always `cd` first, and check the generated config with `cat` before starting the service. |
| Mixed up which public key goes where | Each side holds its own private key and the *other* side's public key. |
 
## Concepts I picked up
 
- Public and private key pairs, and how WireGuard uses them to authenticate peers
- A virtual network interface (`wg0`) and a private subnet inside the tunnel
- IP forwarding and NAT (MASQUERADE) on Linux
- `AllowedIPs` acting as both a routing table and an access list
- Cloud firewalls (Azure NSG) versus the firewall on the VM
- Why DNS can leak around a VPN, and how to prevent it
 
## Security notes
 
- Never commit private keys or full config files to a public repo. This README uses placeholders for keys and the server IP. Consider adding `*.key` and `*.conf` to `.gitignore`.
- The client's private key only needs to exist on the client. Once the Windows config works, it can be deleted from the server with `shred -u`.
- A VPN moves trust from the local network to the server provider. It doesn't make you anonymous.
- Check your organization's network policy before using a VPN to get around restrictions.
 
## Still to do
 
- [ ] Set an Azure budget alert so the VM can't quietly drain the credit
- [ ] Turn on the `ufw` firewall (allow `22/tcp` and `443/udp` first, then enable)
- [ ] Delete `client_private.key` from the server
- [ ] Test from the college network (UDP 443 may be blocked there)
- [ ] Add a phone as a second peer using a QR code
- [ ] Measure the speed and latency overhead with the tunnel on and off
 
## Troubleshooting
 
| Symptom | Check |
|---|---|
| No handshake in `wg show` | The NSG rule must be **UDP 443, Allow**. Check the endpoint IP and port, and both public keys. |
| Handshake works but there's no internet | `sysctl net.ipv4.ip_forward` should say `1`. `iptables -t nat -L POSTROUTING -n` should list MASQUERADE on `eth0`. |
| Works on a hotspot but not on the college network | The network is probably blocking UDP. Try a different port or an SSH tunnel fallback. |
| `Permission denied (publickey)` over SSH | Wrong username, or the wrong public key was added when creating the VM. |
| SSH hangs | Outbound port 22 may be blocked on that network. Try a different network. |
 
## References
 
- [WireGuard quick start](https://www.wireguard.com/quickstart/)
- [WireGuard installation](https://www.wireguard.com/install/)
- [Azure for Students](https://azure.microsoft.com/free/students/)
 
