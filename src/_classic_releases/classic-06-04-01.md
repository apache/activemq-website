---
version: 6.4.1
release_notes: https://github.com/apache/activemq/releases/tag/activemq-6.4.1
release_date: 2026-12-25
title: ActiveMQ 6.4.1 Release
java_version: 17, 21, 25 (25+ recommended for Virtual Threads)
shortDescription: ActiveMQ 6.4.1 is a maintenance release on the 6.4.x series.
redirect_from:
- /../../../activemq-6004001-release
---
Apache ActiveMQ {{ page.version }} was released on {{ page.release_date | date_to_string: "ordinal", "US" }}.

This is an important maintenance release on the 6.4.x series, including:

- KahaDB durable subscription fixes and hardening (subscription identity validation, acknowledgment ordering, topic removal, ...)
- XA and transaction fixes (transaction ID handling and recovery, XA recovery limited to the preparing user, rollback on failed one way send or ack, limits on open transactions)
- new WildcardAuthorizationPlugin and covering write grant required for wildcard publishes
- SSL/TLS fixes (TLS handshake completion during startup, SSL parameters, AMQP client auth flags)
- hardening (LDAP login, WebSocket subprotocols, trusted packages for proxy interfaces, OpenWire exception cause depth, ...)
- fix OSGi manifests on Java 21+ and the Karaf HTTP and WebSocket transports
- other fixes and improvements
- a lot of dependency updates (Spring 7.0.10, Jetty 12.1.16, Jolokia 2.7.0, Netty 4.2.22, ...)

You can find details on the [release notes]({{ page.release_notes }}).
