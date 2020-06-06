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