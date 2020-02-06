download the free trial version of [McAfee Endpoint Security for Linux Threat Prevention](https://www.mcafee.com/enterprise/en-us/downloads/trials.html?pid=endpoint-security)


```bash
tar -zxvf McAfeeTP-10.6.7-118-Eval-standalone.tar.gz
./install-mfetp.sh

/etc/init.d/cma status
```

On-demand file scan logging
```bash
/opt/McAfee/ens/tp/bin/mfetpcli --oasactivitylog enable
cat /var/McAfee/ens/log/tp/mfetpdactivity.log
```

Check Versions
```bash
/opt/McAfee/ens/tp/bin/mfetpcli --version
```

System scan
```bash
/opt/isec/ens/threatprevention/bin/isecav --listtasks
/opt/isec/ens/threatprevention/bin/isecav --runtask --index 1
```

Update signatures
```bash
/opt/isec/ens/threatprevention/bin/isecav --listtasks
/opt/isec/ens/threatprevention/bin/isecav --runtask --index 3
```

Useful Links:  
[Manual DAT Updates for Mcafee Endpoint Security for Linux](https://kc.mcafee.com/corporate/index?page=content&id=KB88234)