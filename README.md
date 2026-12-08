# 695-ET-Project-C
Group 4
By: Alex Shields, Arshdeep Singh, Chad Ervin, Keshab Mondal

# How To Run
After both Kali and Metasploitable are on public network and running:

Kali Command:
Start the dummy server to send login information to
```bash
python3 -m http.server 8080 --bind 10.0.9.3
```

Start the payload
```bash
sudo python3 mitm.py \
--target 10.0.9.4 \
--gateway 10.0.9.1 \
--interface eth0 \
--cidr 10.0.9.0/24 \
--duration 300 \
--execute \
--i-have-authorization \
--enable-forwarding \
--show-payloads
```
Note: Make sure mitm.py is in the same directoy as your pwd.

Metasploitable command:
```bash
curl -i -d "username=student&password=ChadsPasswordUnencrypted!" http://10.0.9.3:8080/login
```

# Screenshots
So below is proof of it working step-by-step incase you aren't able to run it yourself.

![a]()
This image shows both the virtual machines, Kali Linux and Metasploitable, running. It also shows their IP addresses which are used later.

![a]()
This shows the --help command when using mitm.py.

![a]()
This shows starting a dummy server that will act as an unencrypted website (HTTP not HTTPS) that can recieve user/pass login form credentials. Similar to the MITM spoof homework.

![a]()
On a second terminal, run the second command to target Metasploitable. You might have to change the IP addresses per machine.

![a]()
This shows Metasploitable, once infected/hijacked by the MITM attack, pinging firefox

![a]()
This shows basic details from the attacker's POV about what type of request they are sending. This part doesn't show login credentials yet, just proof it works.

![a]()
This shows metasploitable sending a curl request to send a username and password. Because the dummy site is a pure node and there aren't actual ways to handle that request, because it's outside the scope of this project, it shows an error.

![a]()
This shows the plaintext password/username! I highlighted it as well.

![a]()
This shows the ARP table on metasploitable before and after (check the echo statement in the screenshots!) being spoofed.

![a]()
This is proof of cleaning it up. This is what was used (just Ctrl C) to undo the spoofing/ARP poisoning as seen in the above screenshots.
