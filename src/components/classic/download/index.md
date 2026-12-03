---
layout: default_md
title: Download ActiveMQ
title-class: page-title-classic
type: classic
---

#### Summary Table of ActiveMQ Series Status

<table>
  <thead>
    <tr>
      <th>Series</th>
      <th>Status</th>
      <th>Latest Patch Version</th>
      <th>Date of Release</th>
      <th>Unix</th>
      <th>Win64</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #dff0d8;">
      <td>6.4.x</td>
      <td><strong>Active</strong></td>
      <td>6.4.0</td>
      <td>Oct 27th, 2026</td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.4.0/apache-activemq-6.4.0-bin.tar.gz&amp;action=download" title="Download UNIX"><i class="fa fa-download" aria-hidden="true"></i></a></td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.4.0/apache-activemq-6.4.0-bin.zip&amp;action=download" title="Download Win64"><i class="fa fa-download" aria-hidden="true"></i></a></td>
    </tr>
    <tr style="background-color: #dff0d8;">
      <td>6.3.x</td>
      <td><strong>Active</strong></td>
      <td>6.3.3</td>
      <td>Oct 27th, 2026</td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.3.3/apache-activemq-6.3.3-bin.tar.gz&amp;action=download" title="Download UNIX"><i class="fa fa-download" aria-hidden="true"></i></a></td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.3.3/apache-activemq-6.3.3-bin.zip&amp;action=download" title="Download Win64"><i class="fa fa-download" aria-hidden="true"></i></a></td>
    </tr>
    <tr style="background-color: #f0f0f0;">
      <td>6.2.x</td>
      <td><em>Inactive</em></td>
      <td>6.2.10</td>
      <td>Sep 26th, 2026</td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.2.10/apache-activemq-6.2.10-bin.tar.gz&amp;action=download" title="Download UNIX"><i class="fa fa-download" aria-hidden="true"></i></a></td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/6.2.10/apache-activemq-6.2.10-bin.zip&amp;action=download" title="Download Win64"><i class="fa fa-download" aria-hidden="true"></i></a></td>
    </tr>
    <tr style="background-color: #dff0d8;">
      <td>5.19.x</td>
      <td><strong>Active</strong></td>
      <td>5.19.12</td>
      <td>Oct 27th, 2026</td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/5.19.12/apache-activemq-5.19.12-bin.tar.gz&amp;action=download" title="Download UNIX"><i class="fa fa-download" aria-hidden="true"></i></a></td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/5.19.12/apache-activemq-5.19.12-bin.zip&amp;action=download" title="Download Win64"><i class="fa fa-download" aria-hidden="true"></i></a></td>
    </tr>
    <tr style="background-color: #f0f0f0;">
      <td>5.18.x</td>
      <td><em>Inactive</em></td>
      <td>5.18.7</td>
      <td>Mar 19th, 2025</td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/5.18.7/apache-activemq-5.18.7-bin.tar.gz&amp;action=download" title="Download UNIX"><i class="fa fa-download" aria-hidden="true"></i></a></td>
      <td><a href="https://www.apache.org/dyn/closer.cgi?filename=/activemq/5.18.7/apache-activemq-5.18.7-bin.zip&amp;action=download" title="Download Win64"><i class="fa fa-download" aria-hidden="true"></i></a></td>
    </tr>
  </tbody>
</table>

These are the current ActiveMQ releases. For prior releases, please see the [past releases](../documentation/download-archives) page.

It is important to [verify the integrity](#verify-the-integrity-of-downloads) of the files you download.

##### Status Descriptions

<div style="margin-top: 15px;">
  <strong>In Dev</strong>: Actively in development with new features and improvements in progress. This version may not yet be fully stable for production environments.
</div>

<div style="margin-top: 10px;">
  <strong>Active</strong>: Actively supported and recommended for production use. This version receives regular community updates, including new features, security patches, and bug fixes.
</div>

<div style="margin-top: 10px;">
  <strong>Inactive</strong>: Reached end-of-life and is no longer actively maintained. Inactive versions do not receive updates. Not recommended for new deployments; users are encouraged to upgrade to an active version for ongoing community releases.
</div>

#### Schedule & Status

| Series | Broker JMS API Support      | Client JMS API Client       | Java Version | Spring Version | Logging Support              | Web Support            | Camel Version | Status       | Last    | Next | ETA     |
|--------|-----------------------------|-----------------------------|--------------|----------------|------------------------------|------------------------|---------------|--------------|---------|--|---------|
| 6.4.x  | Jakarta JMS 2/3.1 (partial) | Jakarta JMS 2/3.1           | [17,26)            | 7.0.9          | Log4j 2.26.1/Slf4j 2.0.20    | Jetty 12.1.12          | 4.23.0        | **Active**   | 6.4.0   | 6.4.1 | Dec 26 |
| 6.3.x  | Jakarta JMS 2/3.1 (partial) | Jakarta JMS 2/3.1           | [17,26)            | 7.0.9          | Log4j 2.26.1/Slf4j 2.0.20    | Jetty 12.1.12          | 4.22.1        | **Active**   | 6.3.3   | 6.3.4 | Dec 26 |
| 6.2.x  | Jakarta JMS 2/3.1 (partial) | Jakarta JMS 2/3.1           | [17,23)          | 6.2.19         | Log4j 2.25.4/Slf4j 2.0.17    | Jetty 11.0.26          | 4.18.4        | _Inactive_   | 6.2.10   |  |  |
| 6.1.x  | Jakarta JMS 2/3.1 (partial) | Jakarta JMS 2/3.1           | [17,23)          | 6.1.21         | Log4j 2.25.2/Slf4j 2.0.17    | Jetty 11.0.26          | 4.10.5        | _Inactive_ | 6.1.8   |  | |
| 6.0.x  | Jakarta JMS 2/3.1 (partial) | Jakarta JMS 2/3.1           | [17,23)          | 6.0.17         | Log4j 2.22.0/Slf4j 2.0.9     | Jetty 11.0.18          | 4.2.0         | _Inactive_ | 6.0.1   |  |         |
| 5.19.x | Javax JMS 1.1               | Javax JMS 1.1/Jakarta JMS 2 | [11,23)          | 5.3.39         | Log4j 2.26.1/Slf4j 2.0.20    | Jetty 9.4.58.v20250814 | 2.25.4        | **Active**   | 5.19.12  | 5.19.13 | |
| 5.18.x | Javax JMS 1.1               | Javax JMS 1.1/Jakarta JMS 2 | [11,23)          | 5.3.39         | Log4j 2.24.1/Slf4j 2.0.13    | Jetty 9.4.57.v20241219 | 2.25.4        | _Inactive_ | 5.18.7  |   |        |
| 5.17.x | Javax JMS 1.1               | Javax JMS 1.1               | [11,23)          | 5.3.33         | Log4j 2.23.1/Slf4j 1.7.36    | Jetty 9.4.54.v20240208 | 2.25.4        | _Inactive_ | 5.17.7  |  |         |
| 5.16.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.8          | 4.3.30.RELEASE | Reload4j 1.2.24/Slf4j 1.7.36 | Jetty 9.4.53.v20231009 | 2.25.4        | _Inactive_ | 5.16.8  |  |         |
| 5.15.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.8          | 4.3.30.RELEASE | Log4j 1.2.17/Slf4j 1.7.32    | Jetty 9.4.39.v20210325 | 2.25.2        | _Inactive_ | 5.15.16 |  |         |
| 5.14.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.7          | 4.1.9.RELEASE  | Log4j 1.2.17/Slf4j 1.7.13    | Jetty 9.2.13.v20150730 | 2.16.3        | _Inactive_ | 5.14.5  |  |         |
| 5.13.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.7          | 4.1.9.RELEASE  | Log4j 1.2.17/Slf4j 1.7.13    | Jetty 9.2.13.v20150730 | 2.16.3        | _Inactive_ | 5.13.5  |  |         |
| 5.12.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.7          | 3.2.16.RELEASE | Log4j 1.2.17/Slf4j 1.7.10    | Jetty 9.2.6.v20141205  | 2.15.4        | _Inactive_ | 5.12.3  |  |         |
| 5.11.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.7          | 3.2.16.RELEASE | Log4j 1.2.17/Slf4j 1.7.10    | Jetty 9.2.6.v20141205  | 2.14.1        | _Inactive_ | 5.11.4  |  |         |
| 5.10.x | Javax JMS 1.1               | Javax JMS 1.1               | 1.6          | 3.2.8.RELEASE  | Log4j 1.2.17/Slf4j 1.7.5     | Jetty 7.6.9.v20130131  | 2.13.1        | _Inactive_ | 5.10.2  |  |         |

{% assign reversed_releases = site["classic_releases"] | reverse %}

{% for current_release_prefix in site.data.current_releases["classic"] %}
    {% for release in reversed_releases %}
        {% if release.version contains current_release_prefix %}
#### ActiveMQ {{release.version}} ({{release.release_date | date_to_string: "ordinal", "US"}})
[Release Notes]({{ release.release_notes }}) | [Release Page]({{release.url}}) | [Documentation](../documentation) | Java compatibility: **{{release.java_version}}**

Windows|[apache-activemq-{{release.version}}-bin.zip](https://www.apache.org/dyn/closer.cgi?filename=/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.zip&action=download)|[SHA512](https://downloads.apache.org/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.zip.sha512)|[ASC Signature](https://downloads.apache.org/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.zip.asc)
Unix/Linux/Cygwin|[apache-activemq-{{release.version}}-bin.tar.gz](https://www.apache.org/dyn/closer.cgi?filename=/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.tar.gz&action=download)|[SHA512](https://downloads.apache.org/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.tar.gz.sha512)|[ASC Signature](https://downloads.apache.org/activemq/{{release.version}}/apache-activemq-{{release.version}}-bin.tar.gz.asc)
Source Code Distribution:|[activemq-parent-{{release.version}}-source-release.zip](https://www.apache.org/dyn/closer.cgi?filename=/activemq/{{release.version}}/activemq-parent-{{release.version}}-source-release.zip&action=download)|[SHA512](https://downloads.apache.org/activemq/{{release.version}}/activemq-parent-{{release.version}}-source-release.zip.sha512)|[ASC Signature](https://downloads.apache.org/activemq/{{release.version}}/activemq-parent-{{release.version}}-source-release.zip.asc)
            {% break %}
        {% endif %}
    {% endfor %}
{% endfor %}

<br/>

--------------------------------------
#### Verify the Integrity of Downloads

{% include verify_download.md %}
