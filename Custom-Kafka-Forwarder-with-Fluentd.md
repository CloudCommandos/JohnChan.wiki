## Introduction

## Assumptions

## Build your custom fluentd-kafka container image
Create your working directory
```bash
mkdir -p /opt/docker/fluentd-kafka
cd /opt/docker/fluentd-kafka
```

Create `Dockerfile`
```bash
nano Dockerfile
```
```yaml
FROM fluent/fluentd:v1.11-1

# Use root account to use apk
USER root

RUN apk add --no-cache --update --virtual .build-deps \
        sudo build-base ruby-dev \
 && sudo gem install fluent-plugin-elasticsearch \     
 && sudo gem install ruby-kafka -v 1.0.0 \
 && sudo gem install fluent-plugin-kafka -v 0.13.0 \
 && sudo gem sources --clear-all \
 && apk del .build-deps \
 && rm -rf /tmp/* /var/tmp/* /usr/lib/ruby/gems/*/cache/*.gem

COPY fluent.conf /fluentd/etc/
COPY entrypoint.sh /bin/

USER fluent
```

Create script `entrypoint.sh`
```bash
nano entrypoint.sh
```
```bash
#!/bin/sh

#source vars if file exists
DEFAULT=/etc/default/fluentd

if [ -r $DEFAULT ]; then
    set -o allexport
    . $DEFAULT
    set +o allexport
fi

# If the user has supplied only arguments append them to `fluentd` command
if [ "${1#-}" != "$1" ]; then
    set -- fluentd "$@"
fi

# If user does not supply config file or plugins, use the default
if [ "$1" = "fluentd" ]; then
    if ! echo $@ | grep ' \-c' ; then
       set -- "$@" -c /fluentd/etc/${FLUENTD_CONF}
    fi

    if ! echo $@ | grep ' \-p' ; then
       set -- "$@" -p /fluentd/plugins
    fi
fi

exec "$@"
```
Make `entrypoint.sh` executable
```bash
chmod +x entrypoint.sh
```

Create a default `fluent.conf` for the container image
```yaml
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<filter **>
  @type record_modifier

  <record>
    hostname "#{Socket.gethostname}"
  </record>
</filter>

<match **>
  @type copy
  <store>
    @type stdout
    output_type json
  </store>
  <store>
    @type kafka_buffered
    brokers 127.0.0.1:9092
    default_topic fluentd
    compression_codec gzip
    output_include_tag true
    output_include_time true
  </store>
</match>
```

Create your `myfluent.conf` that is to replace the default `fluent.conf` on container start-up
```yaml
<source>
  @type kafka_group

  brokers 10.0.1.41:32780,10.0.1.41:32781,10.0.1.41:32782
  consumer_group cmd-consumer
  topics cmd
  format text
  add_prefix kafka
  retry_emit_limit 10
  time_source kafka
  start_from_beginning false

  # ruby-kafka consumer options
  #max_bytes               (integer) :default => 1048576
  #max_wait_time           (integer) :default => nil (Use default of ruby-kafka)
  #min_bytes               (integer) :default => nil (Use default of ruby-kafka)
  #offset_commit_interval  (integer) :default => nil (Use default of ruby-kafka)
  #offset_commit_threshold (integer) :default => nil (Use default of ruby-kafka)
  #fetcher_max_queue_size  (integer) :default => nil (Use default of ruby-kafka)
  #start_from_beginning    (bool)    :default => true
</source>

<match kafka.**>
  @type kafka2

  # list of seed brokers
  brokers 10.0.1.42:32780,10.0.1.42:32781,10.0.1.42:32782
  use_event_time true

  # buffer settings
  <buffer topic>
    @type file
    path /fluentd/log/td
    flush_interval 1s
  </buffer>

  # data type settings
  <format>
    @type single_value
  </format>

  # topic settings
  topic_key topic
  default_topic fwd.c1.cmd

  # producer settings
  required_acks 1
  compression_codec gzip
</match>
```

Build the container image (You can of course name it as you like)
```bash
docker build -t fluentd-kafka:v1 .
```

Start the container
```bash
docker run --rm -d -v $PWD/myfluent.conf:/fluentd/etc/fluent.conf fluentd-kafka:v1
```