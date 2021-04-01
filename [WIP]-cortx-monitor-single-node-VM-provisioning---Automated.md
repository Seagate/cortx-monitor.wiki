## Single Node VM provisioning

Component: SSPL

Solution: LR2

Cortx version: 2

SSPL version: 2.0.0

## Steps to deploy SSPL on VM

Prepare `template_values.1-node.txt`

Execute the following commands on your VM shell

```

CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/Seagate/cortx-monitor/main" 

curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/setup/sspl_dev_deploy -o sspl_dev_deploy

chmod a+x sspl_dev_deploy

./sspl_dev_deploy --cleanup

./sspl_dev_deploy --setup -L /root/MYRPMS

./sspl_dev_deploy --deploy -L /root/MYRPMS --variable_file /root/template_values.1-node.txt --storage_type 5u84 --server_type physical

```

## Steps to run sanity test

```

url=yaml:///etc/sspl.conf

global_config_url=$(conf $url get "SYSTEM_INFORMATION>global_config_copy_url")

global_config_url=$(echo $global_config_url | tr -d "["\" | tr -d "\"]")

/opt/seagate/cortx/sspl/bin/sspl_setup test --config $global_config_url --plan alerts

```
