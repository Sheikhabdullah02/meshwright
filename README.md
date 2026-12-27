# Meshwright: smart home, smoke alarm and office networks in Cisco Packet Tracer

Three connected-device and network designs, built in Cisco Packet Tracer: a smart home, a smoke alarm and an office network.

## Smart home

![The smart home, with every device joined to one gateway](smart-home/home.jpeg)

Lamps, a siren, a webcam, a thermostat and an air conditioner share one home gateway, and a phone controls them. The rules react on their own:

- Smoke at 0.4 or more sounds the siren and turns on the front and back lamps.
- Movement turns on the webcam.

Open `smart-home/smart-home.pkt`.

## Smoke alarm

![Which devices turn on at four smoke levels](smoke-model/smoke-levels.png)

`smoke-model/smoke-detection.cca` describes the alarm as separate processes that send each other messages, so its logic can be read without the hardware. The fan starts above 80, the alarm above 120 and the lamp above 170.

## Office network

Four departments with three computers each, joined by five switches and one router.

`office-network/office.pkt` holds the layout and cabling, but its switches and router are not set up yet. The files in `office-network/configs` add that:

| Department | VLAN | Network | Gateway |
|---|---|---|---|
| Manager | 10 | 172.16.10.0/24 | 172.16.10.1 |
| Sales | 20 | 172.16.20.0/24 | 172.16.20.1 |
| IT | 30 | 172.16.30.0/24 | 172.16.30.1 |
| Admin | 40 | 172.16.40.0/24 | 172.16.40.1 |

- Each department has its own network, and the router passes traffic between them.
- Computers get their addresses automatically.
- Sales cannot start a connection to Manager, but can reply to one.
- Only IT can sign in to the router and switches, over SSH.
- Each switch port accepts one computer, and unused ports are off.

To apply them:

1. Open `office.pkt` and click a device, then its **CLI** tab.
2. Paste the matching file. Replace `CHANGE-ME` with your own password first.
3. On each computer, open **Desktop > IP Configuration** and choose **DHCP**.
4. Ping between departments. Sales to Manager should fail; the rest should work.

## Limits

I have not yet run the office configuration in Packet Tracer, so do step 4 before relying on it.
