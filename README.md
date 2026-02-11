<h1>Private IRC Network - Anonymous IRC Network Architecture Lab</h1>
<h2>Description</h2>
This project involves architecting a censorship-resistant, anonymous chat network using a split-VM infrastructure. The lab focuses on configuring a Tor Onion Service to route traffic securely to an isolated Workstation, hardening a modern IRC daemon (Ergo) to prevent IP leakage, and managing strict firewall rules to ensure operational security (OPSEC).
<br />

<h2>Languages and Utilities Used</h2>

- <b>Bash Shell</b> 
- <b>YAML</b>
- <b>Tor</b>
- <b>Ergo</b>

<h2>Environments Used </h2>

- <b>Whonix Gateway (Network Node)</b>
- <b>Whonix Workstation (Application Host)</b>
- <b>HexChat (IRC Client)</b>

<h2>Project walk-through</h2>

<h3>Network Architecture and Hidden Service Configuration</h3>
<p align="center">
<b>Configuring the Tor Onion Service</b><br/>
<img src="https://i.imgur.com/dHqmGNc.jpeg" height="80%" width="80%" alt="Tor Config File"/> 
<br />
To ensure anonymity, the server does not listen on a public IP address. Instead, I configured the Whonix Gateway's torrc file to create a Hidden Service. This maps an ephemeral port (6667) on the Gateway to the internal, isolated IP address of the Workstation. <br />
<br />
<b>Firewall Hardening (Sysmaint Mode)</b><br/>
<br />
Using the Principle of Least Privilege, I utilized the Whonix 'Sysmaint' session to modify the internal firewall. I explicitly opened port 6667 to allow ingress traffic from the Gateway while keeping all other ports closed to reduce the attack surface. <br />
<br />
<h3>IRC Daemon Deployment and Configuration</h3>
<p align="center">
<b>Configuring Network Listeners (YAML)</b><br/>
<img src="https://i.imgur.com/mcnbgJ2.jpeg" height="80%" width="80%" alt="YAML Config File"/>
<br />
A critical challenge in this lab was configuring the network binding. By default, IRCds listen on 127.0.0.1 (Localhost). I modified the ircd.yaml configuration to bind to 0.0.0.0, allowing the application to accept the forwarded traffic from the Whonix Gateway while remaining invisible to the clear web. <br />
<br />
<h3>Service Verification & Client Connectivity</h3>
<p align="center">
<b>Verifying Network Isolation via Server Logs</b><br/>
<img src="https://i.imgur.com/zJ31MPR.jpeg" height="80%" width="80%" alt="Ergo Server Logs showing Tor connection and successful HexChat Connection"/>
<br />
Upon launching the daemon, I analyzed the startup logs to verify the network topology. The logs confirm two critical security features:
  <br />
  <br />
1. <b>Real IP Source:</b> The connection request originates from 10.152.152.10, which is the internal IP of the Whonix Gateway. This proves that no direct connections are bypassing the Tor tunnel.
  <br />
  <br />
2. <b>Tor Awareness:</b> The tor=true flag indicates that the daemon has successfully loaded the hidden service configuration.
<br />
<br />
<b>Connecting via Tor</b><br/>
<br />
Using an IRC client configured for Tor proxying, I successfully connected to the generated .onion address. This verifies that the Tor circuit is correctly forwarding traffic through the Gateway to the isolated Workstation without leaking the host's true location. <br />
<br />
</p>
<h2>Conclusion</h2>
<p><b>Network Architecture and Hidden Service Configuration: </b>Successfully architected a split-VM environment using Whonix. Demonstrated proficiency in configuring Tor Hidden Services to forward encrypted traffic from a gateway node to an isolated workstation, effectively masking the physical location of the server. </p>
<br />
<p><b>IRC Daemon Deployment and Configuration: </b>Acquired hands-on experience in deploying modern Go-based server applications in a Linux environment. Proficient in debugging YAML configuration syntax errors and managing network interfaces to ensure services bind correctly within a compartmentalized network. </p>
<br />
<p> <b>Security Hardening and Isolation: </b>Implemented a "Separation of Duties" model by using distinct administrative and user sessions for firewall provisioning and application execution. This structure enforces strict security boundaries and mitigates the impact of potential remote code execution vulnerabilities. </p>
