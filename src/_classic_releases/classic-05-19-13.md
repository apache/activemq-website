---
version: 5.19.13
release_notes: https://github.com/apache/activemq/releases/tag/activemq-5.19.13
release_date: 2026-12-25
title: ActiveMQ 5.19.13 Release
java_version: 11, 17, 21
shortDescription: Maintenance release on the 5.19.x series.
redirect_from:
- /../../../activemq-5019013-release
---
Apache ActiveMQ {{ page.version }} was released on {{ page.release_date | date_to_string: "ordinal", "US" }}.

This is a maintenance release on the 5.19.x series, including:

- KahaDB durable subscription fixes and hardening
- XA and transaction fixes (transaction ID handling and recovery, limits on open transactions, ...)
- new wildcard and composite authorization plugin
- SSL/TLS fixes
- hardening (LDAP login, WebSocket subprotocols, trusted packages for proxy interfaces, OpenWire exception cause depth, ...)
- several dependency updates

You can find details on the [release notes]({{ page.release_notes }}).
