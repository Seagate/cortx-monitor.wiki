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
> ./sspl-prereqs.sh -h
>     -V      <SSPL VERSION>   SSPL product version (LDR_R1 | LDR_R2)
>     -E      <ENVIRONMENT>    Environment type (PROD | DEV)
>     -N      <NODE NAME>      Default 'srvnode-1'
>     -A      <IP ADDRESS>     IP address of controller A (default 10.0.0.2)
>     -B      <IP ADDRESS>     IP address of controller B (default 10.0.0.3)
>     --Ap    <CNTRLR A PORT>  Controller A port
>     --Bp    <CNTRLR A PORT>  Controller B port
>     -U      <USER NAME>      Username for controller
>     -P      <PASSWORD>       Password for controller (Encrypted)
>     -R      <RPMQ Password>  Password for Rabbitmq (Encrypted)
>     --i     <BMC IP>         BMC IP for Node-1
>     --u     <BMC USER>       BMC User for Node-1
>     --p     <BMC PASSWORD>   BMC Password for Node-1 (Encrypted)
>     -T      Target build base url pointed to release bundle base directory,
>             if specified the following directory structure is assumed:
>             <base_url>/
>                 rhel7.7 or centos7.7   <- OS ISO is mounted here
>                 3rd_party              <- CORTX 3rd party ISO is mounted here
>                 cortx_iso              <- CORTX ISO (main) is mounted here
>     --standalone_installation       Configure SSPL 3rd party dependencies like consul, rabbitmq
>     --disable-sub-mgr       For RHEL. To install prerequisites by disabling
>                             subscription manager (usually, not recommended).
>                             If this option is not provided it is expected that
>                             either the system is not RHEL or system is already
>                             registered with subscription manager
>     --cleanup       Remove dependencies

> ./sspl-prereqs.sh **-V** LDR_R2 **-N** srvnode-1 **-E** DEV **-R** 'gAAAAABf15O1SA3wTcbmoU01MAZA0B1dizWk_qnN0K_N8_4P-Gr_UGflQ1Qmz3Xf4VPHHM3416bj72m2FM2f-MU9EWgxGKvQTA==' **-A** 10.0.0.2 **-B** 10.0.0.3 **--Ap** 80 **--Bp** 80 **-U** manage **-P** 'gAAAAAB925O1SA3wTcAmoU01MkiA0B1dixY_snP0u_N2_3P-iR_SGflQ1Qmz3Xf4VPGGM3u16bj52s4FM3e-YU2EWgxGrvGUP==' **--i** 12.1.1.1 **--u** ADMIN **--p** ADMIN123 **--disable-sub-mgr** **--standalone-installation**
