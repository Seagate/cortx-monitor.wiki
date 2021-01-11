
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
CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/mariyappanp/cortx-monitor/EOS-15396_self_prv"

curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/bin/sspl_dev_deploy.sh -o sspl_dev_deploy.sh

chmod a+x sspl_dev_deploy.sh

./sspl_dev_deploy.sh --cleanup

./sspl_dev_deploy.sh --setup_repo
```

`sspl_dev_deploy.sh` takes care of rabbitmq and SSPL RPMS installation and configuration. (Dev Purpose Only)

TODO: Need to update CORTX_MONITOR_BASE_URL with main branch once [PR#258](https://github.com/Seagate/cortx-monitor/pull/258) is merged.

<br>

Refer argument usage for better understanding

```
./sspl_dev_deploy.sh -h
    [-V|--sspl_version   <LDR_R2>]
    [-N|--node           <Node name/id>]
    [-A|--cntrlr_a       <controller A IP>]
    [-B|--cntrlr_b       <controller B IP>]
    [--Ap|--cntrlr_a_port     <controller A Port>]
    [--Bp|--cntrlr_b_port     <controller B Port>]
    [-U|--cntrlr_user    <username>]
    [-P|--cntrlr_pass    <password>]
    [--Ru|--rmq_user     <rabbitmq user>]
    [--Rp|--rmq_passwd   <rabbitmq password>]
    [--i|--bmc_ip        <bmc ip>]
    [--u|--bmc_user      <bmc user>]
    [--p|--bmc_pass      <bmc password>]
    [-L|--local_rpms_path     <local rpms location>]
    [-T|--taregt_build        <target build url>]
    [--St|--storage_type      <storage type>]
    [--Sr|--server_type       <server type>]
    [--standalone_installation]
    [--initialize_sspl]
    [--setup_repo]
    [--cleanup]
    [-h|--help]
```

<br>

**STEP 1: Setup yum repos**

Setup yum repo for local SSPL RPMS deployment

```
./sspl_dev_deploy.sh --setup_repo
```

<br>

In case the deployment is build specific, then setup the yum repo using the build url.

```
./sspl_dev_deploy.sh --setup_repo -T http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/542/
```

<br>

**STEP 2: Generate SSPL RPMS**

```
yum install -y git rpm-build autoconf automake libtool check-devel doxygen gcc openssl-devel graphviz python-pep8
mkdir SSPL
cd SSPL
git clone git@github.com:mariyappanp/cortx-monitor.git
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

```./sspl_dev_deploy.sh -P '!manage' --Rp 'sspl4ever' -L /root/MYRPMS --standalone_installation ;```

`-L` --> Local RPMS path

<br>

In case the deployment is build specific, then build url must be passed.

```
./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 -A 10.0.0.2 -B 10.0.0.3 \
--Ap 80 --Bp 80 -U manage -P '****' \
--Ru sspluser --Rp '****' \
-T http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/542/ \
--St 5u84 --Sr physical --standalone_installation ;
```

`-T` --> Target build URL

<br>

**STEP 4: Setup SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2```

<br>

**STEP 5: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3```

<br><br><br><br>