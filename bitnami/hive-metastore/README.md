# Bitnami Secure Images Helm chart for Apache Hive Metastore

Apache Hive Metastore is a service that stores table definitions and data locations for data lakes. Query engines such as Trino, Starburst, Spark and Flink ask it where data lives and what columns it has.

[Overview of Apache Hive Metastore](https://hive.apache.org/)

This Helm chart is only available under the [Bitnami Secure Images initiative](https://news.broadcom.com/app-dev/broadcom-introduces-bitnami-secure-images-for-production-ready-containerized-applications).

## Before you start

The chart needs an external database (Oracle, PostgreSQL or MySQL) and the JDBC driver jar for it. The driver is not included in the image. Provide it with `jdbcDriver.existingClaim`, or with an init container, as described in the chart documentation.
