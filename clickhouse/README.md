This directory contains the Sematext metrics definition YAMLs and JDBC driver for Yandex ClickHouse DB.

Refer to [Monitoring ClickHouse](https://sematext.com/docs/integration/clickhouse/) for an overview of 
ClickHouse monitoring integration. Go to [https://apps.sematext.com/ui/howto/ClickHouse/overview](https://apps.sematext.com/ui/howto/ClickHouse/overview) for instructions to install & set up Sematext Agent to monitor ClickHouse DB.

Learn more:
* [Monitoring ClickHouse with Sematext](https://sematext.com/blog/clickhouse-monitoring-sematext/)
* [eBook: ClickHouse Monitoring - The Complete Guide](https://sematext.com/resources/clickhouse-monitoring-ebook/)
* [Key Metrics for Monitoring ClickHouse](https://sematext.com/blog/clickhouse-monitoring-key-metrics/)
* [ClickHouse Monitoring Tools](https://sematext.com/blog/clickhouse-monitoring-tools/)

## Permissions

The agent reads system tables only. Users from `users.xml`, including `default`, can read all of them. For a user created with SQL (`CREATE USER`), grant:

```sql
GRANT SELECT ON system.metrics, SELECT ON system.events, SELECT ON system.asynchronous_metrics,
      SELECT ON system.parts, SELECT ON system.replicas, SELECT ON system.dictionaries TO sematext;
GRANT SHOW ON *.* TO sematext;                 -- without it, system.parts and system.columns return no rows
GRANT SELECT ON system.query_log TO sematext;  -- top queries (db-system-query-log.yml)
```

Without the `system.query_log` grant, top queries are not collected, the agent logs one failure about every 30 seconds, and all other metrics keep working. Query text is normalized (literals become `?`) and cut to 150 characters.
