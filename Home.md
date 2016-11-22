[[images/ampt_logo_300.png]]

----

**Note**: AMPT is currently in [alpha][alpha] status and development is underway.

----

Welcome to the ampt-manager wiki!

See **[[AMPT]]** for more information on the AMPT framework and the problems
it solves.

## ampt-manager

The AMPT Manager is a central user console and management service for the AMPT
passive network tools monitor. It is simple to deploy and provides the
following:

* Web-based management console
* Central point for configuration and management of AMPT services, including:
  * Monitored network segments
  * AMPT generator nodes
  * AMPT monitor instances
* Overview of network visibility from the standpoint of monitored segments
* Logging and accounting of events related to monitoring process
* Configurable alerting/notifications when monitors for configured segments
  encounter degraded visibility

Other AMPT components include:

* [ampt-generator][ampt_generator] -  Healthcheck packet generator for the
  AMPT passive network tools monitor
* [ampt-monitor][ampt_monitor] -  Sensor alert monitor core package for the
  AMPT passive network tools monitor

Continue to [[Installation]] for information on setup.


[ampt_generator]: https://github.com/nids-io/ampt-generator
[ampt_monitor]: https://github.com/nids-io/ampt-monitor
[alpha]: http://www.mememaker.net/static/images/memes/4455837.jpg  "This is alpha!"

