# SSH
## Local Port Forward
Forward a port on your local machine to port on a target machine, using the ssh destination as a pivot.  
  
`ssh -L <local port>:<target host>:<target port> <pivot host>`  
  
**Local port:** Port on initiating host to forward to target port  
**Target host:** Host that contains the port you are trying to get to. If listed as "localhost", that is local to the pivot host.  
**Target port:** The port on the target host you are trying to reach.  
**Pivot host:** The host you are SSHing to. The target host:port combination has to be reachable by the pivot host.  
  
**EXAMPLES**  
Forward local port 6543 to a postgresql server listening on localhost only on target host.  
`ssh -L 6543:localhost:5432 postgresql.host`  
  
Forward local port 8080 to `lanwebserver` port 80, pivoting through `dmzwebhost`  
`ssh -L 8080:lanwebserver:80 dmzwebhost`
