# Day 01 - Logical Diagram

A simulation of a SOC environment hosted on Vultr with both an attacker and a defender side.

![Logical Diagram](MyDFIR.png)

## Defender Side — Inside Vultr (Private Network)

- **Elastic & Kibana** — The SIEM. Collects and analyses logs from both servers
- **Windows Server (RDP enabled)** — Managed endpoint that forwards logs to Elastic
- **Ubuntu Server (SSH enabled)** — Same as Windows Server but in Linux
- **osTicket** — Receives alerts from Elastic as tickets for the analyst to triage

## Attacker Side — Outside Private Network

- **Kali Linux** — The attack machine
- **Mythic C2** — Command and control server used to control compromised machines remotely

## The Flow

1. Both servers forward logs to Elastic via their Elastic agents
2. Elastic detects something suspicious and sends an alert to osTicket
3. SOC analyst sees the ticket and investigates in Kibana

> **Note:** Agents don't talk to Elastic directly instead they register and communicate through the Fleet Server first.

## Why is the attacker outside the private network?

Kali and Mythic are placed outside Vultr's private network to simulate a real external threat actor. If they were inside, it wouldn't be a realistic attack scenario.
