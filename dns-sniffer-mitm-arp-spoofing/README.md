# Usage with virtual environment
- create and activate venv:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

- install requirements:
```bash
pip install -r requirements.txt
```

- example of usage:
```bash
sudo ./dns-sniffer.py --network 10.0.0.0/24 --iface wlo1 --routerip 10.0.0.138
```

# Overview

This is a network sniffer that monitors DNS queries to footprint targets on
local network using Man-in-the-Middle ARP Spoofing technique. This includes
better device footprinting via MAC address OUI lookup.

# Youtube Video

https://youtu.be/ox4a734BPxs?si=-fkrnMyqDzdHx6kt
