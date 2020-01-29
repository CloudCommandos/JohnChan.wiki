download the free trial version of [McAfee Endpoint Security for Linux Threat Prevention 10.6.7](https://www.mcafee.com/enterprise/en-us/downloads/trials.html?pid=endpoint-security)


```bash
tar -zxvf McAfeeTP-10.6.7-118-Eval-standalone.tar.gz
./install-mfetp.sh

/etc/init.d/cma status
```

on-demand file scan
```bash
/opt/McAfee/ens/tp/bin/mfetpcli --oasactivitylog enable
```

system scan
```bash
/opt/isec/ens/threatprevention/bin/isecav --listtasks
/opt/isec/ens/threatprevention/bin/isecav --runtask --index 1
```