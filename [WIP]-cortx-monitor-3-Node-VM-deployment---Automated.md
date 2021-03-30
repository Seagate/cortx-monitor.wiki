## Prereq
1. Create `sspl_constants.3-node.txt` file for mapping values to template variables
2. Enable passwordless ssh on the 3 nodes
3. Download sspl_dev_deploy script on all the three nodes
4. Execute the script on any one of the node

> ./sspl_dev_deploy --cleanup

> ./sspl_dev_deploy --setup_repo

> ./sspl_dev_deploy -L /root/MYRPMS --variable_file /root/sspl_constants.3-node.txt -N ssc-vm-2215,ssc-vm-2217

sspl_dev_deploy script will copy the sspl_constants.3-node.txt file to all other nodes.



