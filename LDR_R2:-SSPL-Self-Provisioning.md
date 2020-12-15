All prerequisites files are placed under `low-level/files/opt/seagate/sspl/prerequisites` directory.
This sspl-prereqs.sh script is taking care of initializing consul and rabbitmq.

Features:
1. Installs consul and rabbitmq
2. Feeds sspl.conf into consul
3. Maintains cluster_id, node_id static until consul agent alive
4. Starts  rabbitmq-server
5. Creates user and queues on rabbitmq

Component: SSPL<br>
System Supported: LDR_R2

TODO: Need to update CORTX_MONITOR_BASE_URL with main branch
> CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/mariyappanp/cortx-monitor/EOS-15396_self_prv"

> curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/prerequisites/sspl-prereqs.sh -o sspl-prereqs.sh; chmod a+x sspl-prereqs.sh; 

Refer argument usage for better understanding
> ./sspl-prereqs.sh -h<br><br>
>             [-V|--sspl_version  <LDR_R1, LDR_R2>]<br>
>             [-E|--env   <environment>]<br>
>             [-N|--node  <Node name/id>]<br>
>             [-R|--rpmq_pass    <rabbitmq password>]<br>
>             [-A|--cntrlr_a  <controller A IP>]<br>
>             [-B|--cntrlr_b  <controller B IP>]<br>
>             [--Ap|--cntrlr_a_port  <controller A Port>]<br>
>             [--Bp|--cntrlr_b_port  <controller B Port>]<br>
>             [-U|--cntrlr_user   <username>]<br>
>             [-P|--cntrlr_pass   <password>]<br>
>             [-T|--taregt_build  <target build url>]<br>
>             [--i|--bmc_ip   <bmc ip>]<br>
>             [--u|--bmc_user   <bmc user>]<br>
>             [--p|--bmc_pass   <bmc password>]<br>
>             [--disable-sub-mgr]<br>
>             [--standalone-installation]<br>
>             [--cleanup]<br>
>             [-h|--help]<br>

-R, -p, --p must be encrypted.

> ./sspl-prereqs.sh **-V** LDR_R2 **-N** srvnode-1 **-E** DEV **-R** 'gAAAAABf15O1SA3wTcbmoU01MAZA0B1dizWk_qnN0K_N8_4P-Gr_UGflQ1Qmz3Xf4VPHHM3416bj72m2FM2f-MU9EWgxGKvQTA==' **-A** 10.0.0.2 **-B** 10.0.0.3 **--Ap** 80 **--Bp** 80 **-U** manage **-P** 'gAAAAAB925O1SA3wTcAmoU01MkiA0B1dixY_snP0u_N2_3P-iR_SGflQ1Qmz3Xf4VPGGM3u16bj52s4FM3e-YU2EWgxGrvGUP==' **--i** 12.1.1.1 **--u** ADMIN **--p** ADMIN123 **--disable-sub-mgr** **--standalone-installation**
