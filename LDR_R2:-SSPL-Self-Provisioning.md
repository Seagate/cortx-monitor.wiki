
Component: SSPL

System Supported: LDR_R2

Dependency: cortx-utils

Onward LDR_R2, SSPL can be deployed and initialized without hard dependencies like provisioner and HA.
<br>
## Steps to Deploy and Get SSPL in Active State

**STEP 1: Deploy SSPL (Dev Purpose Only)**

```
CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/mariyappanp/cortx-monitor/EOS-15396_self_prv"

curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/prerequisites/sspl_dev_deploy.sh -o sspl_dev_deploy.sh

chmod a+x sspl_dev_deploy.sh
```
`sspl_dev_deploy.sh` takes care of consul, rabbitmq and SSPL RPMS installation and initialization. (Dev Purpose Only)

TODO: Need to update CORTX_MONITOR_BASE_URL with main branch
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
    [--disable-sub-mgr]
    [--standalone_installation]
    [--cleanup]
    [-h|--help]
```

`-P`, `--Rp`, `--p` must be passed as encrypted text.

```
./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 --Ru sspluser -A 10.0.0.2 -B 10.0.0.3 \
--Ap 80 --Bp 80 -U manage \
-P 'gAAAAABf9D_3hXXdUlQGz7JqRneRoxFfsqwsCMzptquAYfxoDLkACcvXQtBOVwbrArx9ir6Pe76tYVWhDng9E5kvKoD6S1TZzQ==' \
--Ru sspluser \
--Rp 'gAAAAABf9YcL7mFQT6ugQW7iSbmfQHTS8fqI3cyFPwI0TRRrYDvFhnK2vx6j-bH5CRcWo2EDER2XVqfbFbFWOIwoVqBhCLww==' \
-T http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/542/ \
--standalone-installation --St 5u84 --Sr physical
```

<br>

**STEP 2: Setup SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2```

<br>

**STEP 3: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3```

<br>

## Steps to deploy SSPL RPMS on Dev Machine

**STEP 1: Generate SSPL RPMS**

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

**STEP 2: Deploy local SSPL RPMS**

```
./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 --Ru sspluser -A 10.0.0.2 -B 10.0.0.3 \
--Ap 80 --Bp 80 -U manage \
-P 'gAAAAABf9D_3hXXdUlQGz7JqRneRoxFfsqwsCMzptquAYfxoDLkACcvXQtBOVwbrArx9ir6Pe76tYVWhDng9E5kvKoD6S1TZzQ==' \
--Ru sspluser \
--Rp 'gAAAAABf9YcL7mFQT6ugQW7iSbmfQHTS8fqI3cyFPwI0TRRrYDvFhnK2vx6j-bH5CRcWo2EDER2XVqfbFbFWOIwoVqBhCLww==' \
-L /root/MYRPMS \
--standalone-installation --St 5u84 --Sr physical
```

**STEP 3: Setup SSPL**

```/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2```

<br>

**STEP 4: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3```

<br><br><br><br>