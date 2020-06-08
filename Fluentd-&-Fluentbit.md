Fluentbit is designed to be a log collector/forwarder while Fluentd is designed to be a log aggregator. This guide demonstrates how to setup such an architecture.

## Assumptions
Host1 has ip 10.0.1.77/24
Host2 has ip 10.0.1.78/24
All hosts are running with Ubuntu 18.04.

## Install Fluentd on Host1
Download and install Fluentd
```bash
curl -L https://toolbelt.treasuredata.com/sh/install-ubuntu-bionic-td-agent3.sh | sh
```
Enable and start Fluentd
```bash
sudo systemctl enable td-agent.service
sudo systemctl start td-agent.service
```
Check that Fluentd is running
```bash
sudo systemctl status td-agent.service
```
Add into Fluentd config
```bash
sudo nano /etc/td-agent/td-agent.conf
```
```yaml
...
## This is to receive logs forwarded by Fluentbit
<source>
  @type forward
  @id fluentbit_forward
  port 24284
  bind 0.0.0.0
</source>

## This is to receive logs via HTTP POST
<source>
  @type http
  @id input_http
  port 8888
  bind 0.0.0.0
  body_size_limit 32m
  keepalive_timeout 10s
</source>

<match test.**>
  @type file
  @id output_file_test
  path /var/log/td-agent/${tag}/%Y%m%d.%H%M
  append true
  <buffer tag,time>
    timekey 1m
    timekey_wait 10s
  </buffer>
</match>
...
```

### HTTP source type
```yaml
<source>
  @type http
  @id input_http
  port 8888
  bind 0.0.0.0
  body_size_limit 32m
  keepalive_timeout 10s
</source>

<match test.**>
  @type file
  @id output_file_test
  path /var/log/td-agent/${tag}/%Y%m%d.%H%M
  append true
  <buffer tag,time>
    timekey 1m
    timekey_wait 10s
  </buffer>
</match>
```
HTTP source type only takes in POST requests.
```bash
curl -X POST -d 'json={"foo":"bar"}' http://localhost:8888/test
curl -X POST -d 'json={"foo":"bar"}' http://localhost:8888/test.hi1
curl -X POST -d 'json={"foo":"bar"}' http://localhost:8888/test.hi1.sub1
```