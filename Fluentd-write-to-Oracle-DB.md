Install Oracle adapter on your Fluentd node
```bash
td-agent-gem install fluent-plugin-sql
td-agent-gem install activerecord-oracle_enhanced-adapter
```

```yaml
<match test.mem>
  @type sql
  host 10.0.1.77
  port 1521
  database ORCLCDB
  adapter oracle_enhanced
  username sys
  password Oradoc_db1

  <table>
#    table fluentd_log
#    column_mapping 'timestamp:created_at,Mem.total:mem_total,Mem.used:mem_used'
    # This is the default table because it has no "pattern" argument in <table>
    # The logic is such that if all non-default <table> blocks
    # do not match, the default one is chosen.
    # The default table is required.
  </table>
</match>
```


```yaml
[INPUT]
    Name       mem
    Tag        memory_usage
```