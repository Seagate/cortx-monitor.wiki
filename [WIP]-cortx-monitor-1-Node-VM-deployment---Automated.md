./sspl_dev_deploy --cleanup

./sspl_dev_deploy --setup_repo

./sspl_dev_deploy -L /root/MYRPMS --variable_file /root/constants.1-node.txt --storage_type 5u84  --server_type physical

url=yaml:///etc/sspl.conf

global_config_url=$(conf $url get "SYSTEM_INFORMATION>global_config_copy_url")

global_config_url=$(echo $global_config_url | tr -d "["\" | tr -d "\"]")

/opt/seagate/cortx/sspl/bin/sspl_setup test --config $global_config_url --plan alerts
