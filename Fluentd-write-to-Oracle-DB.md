Install Oracle Instant Client
* Client Package - Basic or Basic Lite  
* Client Package - SDK  
* Client Package - SQL*Plus  

from [here](https://www.oracle.com/sg/database/technologies/instant-client/downloads.html)
E.g.
```
wget https://download.oracle.com/otn_software/linux/instantclient/19600/instantclient-basic-linux.x64-19.6.0.0.0dbru.zip
wget https://download.oracle.com/otn_software/linux/instantclient/19600/instantclient-sqlplus-linux.x64-19.6.0.0.0dbru.zip
wget https://download.oracle.com/otn_software/linux/instantclient/19600/instantclient-sdk-linux.x64-19.6.0.0.0dbru.zip
```

Unzip the packages (Change the path accordingly)
```bash
mkdir -p /opt/oracle
cd /opt/oracle
unzip path/to/instantclient-basic-linux.x64-19.6.0.0.0dbru.zip
unzip path/to/instantclient-sqlplus-linux.x64-19.6.0.0.0dbru.zip
unzip path/to/instantclient-sdk-linux.x64-19.6.0.0.0dbru.zip
```

Install dependency
```bash
apt-get install libaio1
```

Set environment variables (change the instantclient folder name accordingly)
```bash
nano ~/.bashrc
```
```yaml
...
export LD_LIBRARY_PATH=/opt/oracle/instantclient_19_6
export PATH=/opt/oracle/instantclient_19_6:$PATH
```

Exit your current session and login again or run the following commands
```bash
export LD_LIBRARY_PATH=/opt/oracle/instantclient_19_6
export PATH=/opt/oracle/instantclient_19_6:$PATH
```

Install Oracle adapter and dependencies on your Fluentd node
```bash
td-agent-gem install ruby-oci8 -v "~> 2.2.5" --no-ri --no-rdoc
td-agent-gem install fluent-plugin-sql -v "~> 0.6.1" --no-ri --no-rdoc
td-agent-gem install activerecord-oracle_enhanced-adapter -v "~> 1.8.2" --no-ri --no-rdoc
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