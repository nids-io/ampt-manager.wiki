[[images/ampt_logo_300.png]]

Welcome to the ampt-manager wiki!

## What is AMPT?

AMPT is a practical framework designed to aid those who operate network IDS
sensors and similar passive security monitoring systems. A tailored approach
is needed to actively monitor the health and functionality of devices that
provide a service based on capturing and inspecting network traffic. AMPT
supports these types of systems by allowing operators to validate traffic
visibility and event logging on monitored network segments. When traffic
visibility is interrupted, AMPT can send alerts to immediately notify admins.
Examples of systems that can benefit from this type of monitoring are:

* [Suricata IDS][suricata]
* [Snort IDS][snort]
* [Bro IDS][bro]
* [Moloch][moloch]

## What problem does AMPT solve?

AMPT was designed with the realization that passive monitoring systems, if not
constantly verified, may lose visibility to network traffic due to various
factors. These factors are often out of control of the team operating the
monitoring infrastructure. For example, network device admins may remove or
alter SPAN/mirror ports without notice, or re-cable network links and bypass
TAPs, or simply route traffic differently than previously configured. These
types of changes can render passive network security monitoring equipment like
IDS sensors blind, causing a loss of visibility on network traffic. When this
visibility loss occurs, admins may have no way of verifying that traffic
monitoring is impacted. This is because unlike standard network services,
degradation of passive security monitoring service may not result in any
observable change or outage on the network. Especially when a single NIDS
sensor is monitoring traffic from multiple network segments on an aggregated
network port, there may be no way to determine that all expected segments are
feeding traffic. Administrators may not become aware of such a visibility loss
on the network for days, weeks, months or years&mdash;and probably not until
after a security incident occurs unchecked, leading to discovery of the issue
after a manual audit is completed.

AMPT's goal is to add predictability and verification to the practice of
monitoring network traffic and aid admins in maintaining operational and
effective security monitoring services.

## How AMPT works

AMPT is based on a few simple concepts that work together to allow monitoring
of passive network sniffing devices:

* **Monitored segments**: network segments or links that are monitored by
  passive sensing devices and for which continual visibility is critical.
* **Traffic monitors or sensors**: any sensor device such as a network IDS
  (NIDS), full packet capture system, NSM sensor, etc. which is utilized
  to capture or inspect network traffic streams, typically for purposes
  of security monitoring.
* **Passive traffic monitoring**: passive monitoring indicates the use of a
  network sensor to inspect a copy of traffic sent on a link, typically by
  receiving a copy of the traffic from a network TAP or a mirror/SPAN port
  on another network infrastructure device such as a switch. AMPT
  differentiates passive devices from devices such as IPS sensors, which sit
  inline on the network link. Problems of network visibility loss are
  typically encountered with passive monitoring devices; when an inline
  device loses visibility, it's typically known because traffic forwarding
  is impacted. Visibility losses on passive devices typically cause no
  network outage and may therefore go unnoticed for extended periods of
  time.
* **Probe packets**: IP packets that are specially crafted with the intent of
  being sent on the wire and routed to a destination on the other end of a
  monitored network link. Probe packets follow a specification defined in
  Monitored Segments, and allow the destination IP address, destination
  port, and IP transport protocol (TCP or UDP) to be defined. Probe packets
  contain a special string in the payload, and are designed to match an IDS
  rule used to identify probe packets on target sensors:

      0c56f99b-cf66-4679-9be2-3b6384c27586.NIDS_HEALTH_CHECK

### AMPT monitoring workflow

The following steps outline the process supported by AMPT components:

1. On a scheduled basis, the AMPT manager determines active Monitored
   Segments, dispatches probe requests to the AMPT generator, and logs probe
   dispatch.
1. The AMPT generator(s) crafts probe packets and sends them to specified
   destinations.
1. Functional NIDS sensors with visibility to the monitored segment alert on
   probe packets triggering the healthcheck rule.
1. The AMPT monitor(s) catches the healthcheck alerts and send an event to
   the AMPT manager to log probe receipt.
1. On a scheduled basis, the AMPT manager verifies events received for active
   monitored segments and alerts when events are not received within the
   configured time period.


[suricata]: https://suricata-ids.org/
[snort]: https://www.snort.org/
[bro]: https://www.bro.org/
[moloch]: https://github.com/aol/moloch

