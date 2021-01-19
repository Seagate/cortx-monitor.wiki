
## Self Provisioning:

<br>

Onward LDR_R2, SSPL can be deployed and initialized without hard dependencies like provisioner, consul and HA.

Component: SSPL

System Supported: LDR_R2

**Pre-requisites:**
* Ensure yum repos are set
* Ensure rabbitmq-server, cortx-py-utils RPMs are installed
* Ensure SSPL RPMs are installed

### Steps to initialize SSPL

**STEP 1: Setup SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2```

**STEP 2: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3```

<br>

## Steps to deploy SSPL on Dev Machine (**Dev Purpose Only)

**Pre-requisites:**

```
CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/Seagate/cortx-monitor/main" 

curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/setup/sspl_dev_deploy.sh -o sspl_dev_deploy.sh

chmod a+x sspl_dev_deploy.sh

./sspl_dev_deploy.sh --cleanup

./sspl_dev_deploy.sh --setup_repo
```

`sspl_dev_deploy.sh` takes care of rabbitmq and SSPL RPMS installation and configuration. (Dev Purpose Only)

TODO: Need to update CORTX_MONITOR_BASE_URL with main branch once [PR#264](https://github.com/Seagate/cortx-monitor/pull/264) is merged.

<br>

Refer argument usage for better understanding

```
./sspl_dev_deploy.sh -h
   OPTION:
    -V      <PRODUCT VERSION>   Product version (Default 'LDR_R2')
    -N      <NODE NAME>         Default 'srvnode-1'
    -A      <IP ADDRESS>        IP address of controller A (default '10.0.0.2')
    -B      <IP ADDRESS>        IP address of controller B (default '10.0.0.3')
    --Ap    <CNTRLR A PORT>     Controller A port (default '80')
    --Bp    <CNTRLR A PORT>     Controller B port (default '80')
    -U      <USER NAME>         Username for controller (default 'manage')
    -P      <PASSWORD>          Password for controller
    --Ru    <RMQ USER>          Username for Rabbitmq (default 'sspluser')
    --Rp    <RMQ PASSWORD>      Password for Rabbitmq
    --i     <BMC IP>            BMC IPV4 for Node-1 (default '')
    --u     <BMC USER>          BMC User for Node-1 (default '')
    --p     <BMC PASSWORD>      BMC Password for node (default '')
    -L      <LOCAL RPMS PATH>   Local RPMS location
    -T      <TARGET BUILD>      Target build base url pointed to release bundle base directory,
                if specified the following directory structure is assumed:
                <base_url>/
                    centos7.7   <- OS ISO is mounted here
                    3rd_party   <- CORTX 3rd party ISO is mounted here
                    cortx_iso   <- CORTX ISO (main) is mounted here
    --standalone_installation   Configure SSPL 3rd party dependencies like consul, rabbitmq
    --initialize_sspl           Initialize SSPL
    --setup_repo                Setup yum repos
    --St    <STORAGE TYPE>      Storage type  ie. jbod, rbod, 5u84, virtual
    --Sr    <SERVER TYPE>       Server type   ie. physical, virtual
    --cleanup                   Stop sspl-ll and remove installed SSPL RPMs
```

Must pass either `-L` or `-T`

<br>

**STEP 1: Setup yum repos**

Setup yum repo for local SSPL RPMS deployment

```
./sspl_dev_deploy.sh --setup_repo
```

<br>

**How to do build specific deployment?**

setup the yum repo using the build url.

```
./sspl_dev_deploy.sh --setup_repo -T http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/sspl_17/prod/
```

where `sspl_17` is the build number

<br>

**STEP 2: Generate SSPL RPMS**

```
yum install -y git rpm-build autoconf automake libtool check-devel doxygen gcc openssl-devel graphviz python-pep8
mkdir SSPL
cd SSPL
git clone git@github.com:Seagate/cortx-monitor.git
cd cortx-monitor
cat VERSION    --> This should be 2.0.0 if not, checkout to correct repo
./jenkins/build.sh
mkdir -p /root/MYRPMS
scp /root/rpmbuild/RPMS/x86_64/* /root/MYRPMS
scp /root/rpmbuild/RPMS/noarch/* /root/MYRPMS
```

**STEP 3: Deploy local SSPL RPMS**

```
./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 -A 10.0.0.2 -B 10.0.0.3 \
--Ap 80 --Bp 80 -U manage -P '****' \
--Ru sspluser --Rp '****' \
-L /root/MYRPMS \
--St virtual --Sr virtual --standalone_installation ;
```

or 

```./sspl_dev_deploy.sh -L /root/MYRPMS --standalone_installation ;```

`-L` --> Local RPMS path

<br>

In case the deployment is build specific, then build url must be passed.

```
./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 -A 10.0.0.2 -B 10.0.0.3 \
--Ap 80 --Bp 80 -U manage -P '****' \
--Ru sspluser --Rp '****' \
-T http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/sspl_17/prod/ \
--St 5u84 --Sr physical --standalone_installation ;
```

`-T` --> Target build URL

<br>

**STEP 4: Setup SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2```

<br>

**How to run sanity test for SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_test sanity```

Test cases will be executed successfully only for enabled sensors, it depends on the platform type. Otherwise skipped.

Note: On VM, we can enable all tests by providing `-Sr rbod` and `-St physical` during sspl_dev_deploy.sh execution. That will override config in /etc/sspl.conf.

**How to enable DEBUG mode for SSPL**

we can set SSPL log_level to DEBUG by changing that in /etc/sspl.conf. Once done, restart SSPL to see the impact on SSPL log.

<br>

**STEP 5: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3```

<br><br><br><br>