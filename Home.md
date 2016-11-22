[[images/ampt_logo_300.png]]

Welcome to the ampt-manager wiki!

## What is AMPT?

AMPT is the active monitor for passive tools. The toolset allows operators
of network IDS sensors and related passive monitoring systems to verify
devices’ visibility to traffic streams on monitored network segments, and to
be alerted when that visibility is interrupted.

## What problem does AMPT solve?

AMPT was designed with the realization that passive monitoring systems, if not
constantly verified, may lose visibility to network traffic due to various
factors. These factors are often out of control of the team operating the
monitoring infrastructure. For example, network device admins may remove or
alter SPAN/mirror ports without notice, or recable network links and bypass
TAPs, or simply route traffic differently than previously configured. These
types of changes can blind passive network security monitoring equipment like
IDS sensors, causing a loss of visibility on network traffic. When this
visibility loss occurs, admins may have no way of verifying that traffic
visibility loss is occurring. This is because unlike standard network
services, degradation of passive security monitoring service may not result in
any observable change or outage on the network. Especially when a single NIDS
sensor is monitoring multiple segments worth of traffic on an aggregated
network port, there may be no way to determine that all expected segments are
feeding traffic. In some cases, administrators may not become aware of such a
visibility loss on the network for days, weeks, months or years&mdash;and
probably not until after a security incident occurs unchecked, leading to
discovery of the issue after a manual audit is completed.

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
  traffic monitor to inspect a copy of network traffic sent on a link,
  typically by receiving the traffic from a network TAP or a mirror/SPAN
  port on another network infrastructure device such as a switch. AMPT
  differentiates passive devices from "active" devices such as IPS sensors,
  which sit inline on the network link. Problems of network visibility loss
  are typically encountered with passive monitoring devices; when an inline
  device looses visibility, it's typically known because traffic forwarding
  is impacted. Visibility losses on passive devices typically cause no
  network outage and may therefore go unnoticed for extended periods of time.
* **Probe packets**: IP packets that are specially crafted with the intent of
  being sent on the wire and routed to a destination on the other end of a
  monitored network link. Probe packets follow a specification given along
  with Monitored Segments, and allow the destination IP address, destination
  port, and IP transport protocol (TCP or UDP) to be defined. Probe packets
  contain a special string in the payload, and are designed to match an IDS
  rule used to identify probe packets on target sensors:

          0c56f99b-cf66-4679-9be2-3b6384c27586.NIDS_HEALTH_CHECK

### AMPT workflow

The following steps outline the process followed by AMPT components:

1. On a scheduled basis, the AMPT manager determines active Monitored
   Segments, dispatches probe requests to the AMPT generator, and logs probe
   dispatch
1. The AMPT generator(s) crafts probe packets and sends them to specified
   destinations
1. Functional NIDS sensors with visibility to the monitored segment alert on
   probe packets triggering the healthcheck rule
1. The AMPT monitor(s) catches the healthcheck alerts and send an event to
   the AMPT manager to log probe receipt
1. On a scheduled basis, the AMPT manager verifies events received for active
   monitored segments and alerts when events are not received within the
   configured time period
