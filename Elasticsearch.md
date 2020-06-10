
## Install Elasticsearch 7
Download and install GPG key
```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
```

Install prerequisite
```bash
sudo apt-get install apt-transport-https
```

Add repository
```bash
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```

Update repository and install Elasticsearch
```bash
sudo apt-get update && sudo apt-get install elasticsearch
```

Enable and start Elasticsearch
```bash
sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service
```

Check that Elasticsearch's web portal is up
```bash
curl localhost:9200
```

You should see something like this
```yaml
{
  "name" : "hostname",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "SARHlClNQFO20BPwSAS1Ow",
  "version" : {
    "number" : "7.7.1",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "ad56dce891c901a492bb1ee393f12dfff473a423",
    "build_date" : "2020-05-28T16:30:01.040088Z",
    "build_snapshot" : false,
    "lucene_version" : "8.5.1",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

## Configure Elasticsearch
Edit the `network.host` and 'discovery.seedhost' properties according to your setup
```yaml
...
network.host: 10.0.1.77
...
discovery.seed_hosts: ["10.0.1.77"]
...
```

Restart Elasticsearch
```
sudo systemctl restart elasticsearch
```