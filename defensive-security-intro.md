# Defensive Security Intro, a Hands-On Look at SOC Work

**Date:** 2026-12-15
**Platform:** TryHackMe, Defensive Security Intro
**Level:** Foundations
**Focus:** How a security team detects, investigates and responds to an attack

## Summary
This beginner room puts you in the role of a defender. Using a simulated security dashboard, I followed one attack through three stages: spotting it, understanding it, and stopping it. It gave me a clear picture of what a SOC analyst does day to day.

## What I did

### 1. Detect: monitoring the alerts
I reviewed the alerts on the security dashboard and picked out the most suspicious one. From that alert I identified the source IP address of the attacker. This showed me that SOC work often starts with sorting many alerts and deciding which one needs attention first.

### 2. Investigate: thinking like the attacker
I used the dashboard's investigation view to see which pages the attacker tried to visit, and found the most recent page they reached. The room stressed an important mindset: attackers can be loud and aggressive, trying many things quickly, or quiet and patient, waiting for the right moment. Understanding how attackers behave helps defenders spot them.

### 3. Respond: stopping the attack
Once I knew who the attacker was and what they were trying to do, I took three defensive actions:
- **Blocked** the attacker's IP address and connection.
- **Slowed down** the activity against important pages, which limits how fast an attacker can try things.
- **Turned on protection** to help prevent a similar attack in the future.

## Key terms
| Term | My explanation |
|------|----------------|
| SOC | A team that monitors systems, investigates alerts and responds to incidents |
| Alert | A warning that something might be wrong, which needs checking |
| IP address | A network address that identifies a device, used to track where activity comes from |
| Blocking | Stopping traffic from a specific source from reaching the system |
| Rate limiting | Restricting how often requests can be made, to slow down attacks |

## What I learned
- SOC work follows a cycle: **detect, investigate, respond**.
- Not every alert is an attack. Analysts must decide which ones really matter.
- Knowing how attackers think makes defense stronger.
- Good response combines stopping the current attack and preventing the next one.

## What was hard
The hardest part was deciding which alert deserved attention first, since several looked unusual at a glance. Looking closely at where each alert came from and how it behaved helped me pick the one that was really suspicious. It showed me that analysts need to slow down and check the details rather than react to the first thing they see.

## How this connects to a real SOC job
A Tier 1 analyst spends much of the day doing exactly this: watching alerts, investigating the suspicious ones, and escalating or acting on them. This room gave me a first, simple version of that workflow.

## Next steps
Networking basics (IP, ports, DNS, TCP), so I can understand what I see in real alerts and logs.
