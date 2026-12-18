# Bitnami Secure Images Helm chart for Apache Ranger

Apache Ranger provides centralized, fine-grained authorization and auditing for data platforms. The chart deploys Ranger Admin, which hosts the policy web UI and REST API, with optional Ranger Usersync to synchronize users and groups and optional Ranger KMS to manage encryption keys.

[Overview of Apache Ranger](https://ranger.apache.org)

This Helm chart is only available under the [Bitnami Secure Images initiative](https://news.broadcom.com/app-dev/broadcom-introduces-bitnami-secure-images-for-production-ready-containerized-applications).

## Before you start

The chart installs PostgreSQL by default; to use an existing server, set `postgresql.enabled=false` and `externalDatabase.host`, together with the database administrator password. Ranger KMS is disabled by default (`kms.enabled`). The Apache Atlas tag synchronization (Tagsync), the audit store and the PDP are not part of the chart.
