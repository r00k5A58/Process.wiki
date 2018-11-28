# Local Port Forward (-L)  
Forward a port on your local machine to port on a target machine, using the ssh destination as a pivot.  
  
`ssh -L <local port>:<target host>:<target port> <pivot host>`  
  
**Local port:** Port on initiating host to forward to target port  
**Target host:** Host that contains the port you are trying to get to. Must be reachable by the pivot host. If listed as "localhost", that is local to the pivot host.  
**Target port:** The port on the target host you are trying to reach.  
**Pivot host:** The host you are SSHing to. The target host:port combination has to be reachable by the pivot host.  
  
**EXAMPLES**  
Forward local port 6543 to a postgresql server listening on localhost only on `psqlhost`.  
`user@lanhost$ ssh -L 6543:localhost:5432 psqlhost`  
`user@lanhost$ psql -h 127.0.0.1 -p 6543`  
  
Forward local port 8080 to `lanwebserver` port 80, pivoting through `dmzwebhost`  
`user@lanhost$ ssh -L 8080:lanwebserver:80 dmzwebhost`  
`user@lanhost$ curl http://127.0.0.1:8080`  
  
You can also forward ports to multiple hosts in a single SSH connection.  
`ssh -L 8080:lanwebserver:80 -L 9090:2lanwebserver:80 dmzwebhost`  
# Remote Port Forwarding (-R)  
Forward a port on the remote pivot host to a port on a host the initiating client can communicate with.  
  
`ssh -R <remote port>:<target host>:<target port> <pivot host>`  
  
**Remote port:** Port on the pivot host that will be forwarded to the target host:port  
**Target host:** Host that contains the port you are forwarding to. Must be from the initiating client. If listed as "localhost", this refers to the initiating client.  
**Target port:** Port on the target host accessible by the initiating client.  
**Pivot host:** The host that contains the port that will be forwarded to the target host:port.  

**EXAMPLES**  
Allow `internethost` on the other side of a firewall to access a locally listening web server  
`user@lanhost1$ ssh -R 8080:localhost:80 internethost`  
`user@internethost$ curl http://127.0.0.1:8080`  
  
Allow `internethost` to ssh to `lanhost2` on your local network  
`user@lanhost1$ ssh -R 2222:lanhost2:22 internethost`  
`user@internethost$ ssh -p 2222 127.0.0.1`

Forward 10000 on `internethost` to 8080 on `lanhost2`, and 20000 on `internethost` to 8443 on `lanhost3`  
`user@lanhost1$ ssh -R 10000:lanhost2:8080 -R 20000:lanhost3:8443 internethost`  
# ProxyJump (-J)  
SSH to a remote, unreachable host by jumping through an intermediary ssh host.   
  
`ssh -J <jump host> <target host>`  
  
**Jump host:** Intermediary host that has server access to our client and client access to our intended server. Obeys [user@]address[:port] syntax if necessary. Can support multiple hops by comma separating additional jump hosts.  
**Target host:** Intended ssh destination.  
  
**EXAMPLES**  
Imagine the following network path:  
`attacker` --- `dmzhost` --- `serverhost` --- `workstation` --- `admintarget`  
We could forward a port from our local `attacker` machine to the `admintarget` host with the following command.  
  
`user@attacker$ ssh -J dmzhost,serverhost -L 5432:admintarget:5432 workstation`  
`user@attacker$ psql -h 127.0.0.1 -p 5432`  
# Dynamic Port Forward (-D)  
Create a SOCKS proxy on a local port. All traffic funneled through the SOCKS proxy will transit through the SSH tunnel and connect to the target server via the pivot host. SOCKS4 and SOCKS5 are supported in modern SSH.  
  
`ssh -D <proxy port> <pivot host>`  
  
**Proxy port:** Local port on the initiating client. Set proxy applications (browser proxy settings, proxychains, etc) to this port.  
**Pivot host:** The host the proxied traffic will connect from.  
  
**EXAMPLES**  
Imagine you've compromised a host on an internal network and have SSH access to that host. On the same protected network as your compromised host are several web servers you would like to access.  
`attacker` --- (firewall) --- `pivothost` --- `webserver`  
  
`user@attacker$ ssh -D 8081 pivothost`  
`user@attacker$ curl -x socks5://127.0.0.1:8081 http://webserver/`  