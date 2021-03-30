## Prereq
1. Enable passwordless ssh on the 3 nodes
2. Prepare sspl_constants.ini file for mapping values to template variables
3. Download sspl_dev_deploy script on all the three nodes
4. Execute the script on any one of the node

> ./sspl_dev_deploy --cleanup

> ./sspl_dev_deploy --setup_repo

> ./sspl_dev_deploy -L /root/MYRPMS --variable_file /root/constants.1-node.txt -N ssc-vm-2215,ssc-vm-2217



