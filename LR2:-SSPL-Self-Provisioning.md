
## Self Provisioning:

<br>

Onward LR2, SSPL can be deployed and initialized without hard dependencies like provisioner, consul, and HA.

Component: SSPL

System Supported: LR2

**Pre-requisites:**
* Ensure yum repos are set
* Ensure rabbitmq-server, cortx-py-utils RPMs are installed
* Ensure SSPL RPMs are installed

### Steps to initialize SSPL

**STEP 1: Setup SSPL**

```
/opt/seagate/cortx/sspl/bin/sspl_setup post_install --config [<global_config_url>]
/opt/seagate/cortx/sspl/bin/sspl_setup init --config [<global_config_url>]
/opt/seagate/cortx/sspl/bin/sspl_setup config --config [<global_config_url>]
/opt/seagate/cortx/sspl/bin/sspl_setup check
```

**STEP 2: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster --nodes node2,node3```

<br>

## Steps to deploy SSPL on Dev Machine (**Dev Purpose Only)

**Pre-requisites:**

```
yum install -y git rpm-build autoconf automake libtool check-devel doxygen gcc openssl-devel graphviz python-pep8 python36-devel libffi-devel

CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/satish-seagate/cortx-monitor/eos-16520-main-converting_sspl_dev_deploy_shell_to_python" 

curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/setup/sspl_dev_deploy -o sspl_dev_deploy

chmod a+x sspl_dev_deploy

./sspl_dev_deploy --cleanup

./sspl_dev_deploy --setup_repo
```

`sspl_dev_deploy` takes care of rabbitmq and SSPL RPMS installation and configuration. (Dev Purpose Only)

**TODO:** Need to update CORTX_MONITOR_BASE_URL with the main branch once [PR#284](https://github.com/Seagate/cortx-monitor/pull/284) is merged.

<br>

Refer argument usage for better understanding

```
./sspl_dev_deploy -h
usage: sspl_dev_deploy [-h] [-V PRODUCT_VERSION] [-A CNTRLR_A] [-B CNTRLR_B]
                       [-L LOCAL_RPMS_PATH] [-T TARGET_BUILD_URL]
                       [-Ap CNTRLR_A_PORT] [-Bp CNTRLR_B_PORT]
                       [-U CNTRLR_USER] [-P CNTRLR_PASS] [-i BMC_IP]
                       [-u BMC_USER] [-p BMC_PASSWD] [-Ru RMQ_USER]
                       [-Rp RMQ_PASSWD] [-St STORAGE_TYPE] [-Sr SERVER_TYPE]
                       [-N CLUSTER_NODES] [--standalone_installation]
                       [--setup_repo] [--cleanup]

SSPL prerequisite script. (Bounded to single node provisioning)

optional arguments:
  -h, --help            show this help message and exit
  -V PRODUCT_VERSION, --product_version PRODUCT_VERSION
                        Product version
  -A CNTRLR_A, --cntrlr_a CNTRLR_A
                        Controller-A IP
  -B CNTRLR_B, --cntrlr_b CNTRLR_B
                        Controller-B IP
  -L LOCAL_RPMS_PATH, --local_rpms_path LOCAL_RPMS_PATH
                        Local RPMS location
  -T TARGET_BUILD_URL, --target_build_url TARGET_BUILD_URL
                        Target build base url pointed to release bundle base
                        directory. if specified the following directory
                        structure is assumed: <base_url>/ centos7.7 <-- OS ISO
                        is mounted here 3rd_party <-- CORTX 3rd party ISO is
                        mounted here cortx_iso <-- CORTX ISO (main) is mounted
                        here
  -Ap CNTRLR_A_PORT, --cntrlr_a_port CNTRLR_A_PORT
                        Controller-A Port
  -Bp CNTRLR_B_PORT, --cntrlr_b_port CNTRLR_B_PORT
                        Controller-B Port
  -U CNTRLR_USER, --cntrlr_user CNTRLR_USER
                        Controller Username
  -P CNTRLR_PASS, --cntrlr_pass CNTRLR_PASS
                        Controller Password  (Encrypted)
  -i BMC_IP, --bmc_ip BMC_IP
                        BMC IP
  -u BMC_USER, --bmc_user BMC_USER
                        BMC User
  -p BMC_PASSWD, --bmc_passwd BMC_PASSWD
                        BMC Password         (Encrypted)
  -Ru RMQ_USER, --rmq_user RMQ_USER
                        Rabbitmq username
  -Rp RMQ_PASSWD, --rmq_passwd RMQ_PASSWD
                        Rabbitmq password    (Encrypted)
  -St STORAGE_TYPE, --storage_type STORAGE_TYPE
                        Storage type ie. jbod, rbod, 5u84, virtual
  -Sr SERVER_TYPE, --server_type SERVER_TYPE
                        Server type ie. physical, virtual
  -N CLUSTER_NODES, --cluster_nodes CLUSTER_NODES
                        Nodes separated by delimeter ',' ie. node1,node2
  --standalone_installation
                        Configure SSPL 3rd party dependencies like consul,
                        rabbitmq
  --setup_repo          Setup yum repos
  --cleanup             Stop sspl-ll and remove installed SSPL RPMs
```

<br>

**STEP 1: Setup yum repos**

Setup yum repo for local SSPL RPMS deployment

```
./sspl_dev_deploy --setup_repo
```

<br>

**How to setup yum repos for build specific deployment?**

setup the yum repo using the build URL.

```
./sspl_dev_deploy --setup_repo -T http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/sspl_17/prod/
```

where `sspl_17` is the build number

<br>

**STEP 2: Generate SSPL RPMS**

```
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

**STEP 3: Deploy local SSPL RPMS and Setup SSPL**

Use encrypted text for -P and -Rp.

```
./sspl_dev_deploy  -V LR2  -A 10.0.0.2  -B 10.0.0.3 \
-Ap 80  -Bp 80  -U manage  -P '****' \
-Ru sspluser  -Rp '****' \
-L /root/MYRPMS \
-St virtual  -Sr virtual  --standalone_installation ;
```

or 

```./sspl_dev_deploy -L /root/MYRPMS --standalone_installation ;```

`-L` --> Local RPMS path

`****` --> Encrypted password

<br>

In case the deployment is build specific, then build url must be passed.

```
./sspl_dev_deploy  -V LR2  -A 10.0.0.2  -B 10.0.0.3 \
-Ap 80  -Bp 80  -U manage  -P '****' \
-Ru sspluser  -Rp '****' \
-T http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/sspl_17/prod/ \
-St 5u84  -Sr physical  --standalone_installation ;
```

`-T` --> Target build URL

`****` --> Encrypted password

<br>

**STEP 4: Start SSPL Service**

```
[root@ssc-vm-1919.colo.seagate.com ~]# systemctl start sspl-ll

[root@ssc-vm-1919.colo.seagate.com ~]# systemctl status sspl-ll
● sspl-ll.service - SSPL Low Level Process
   Loaded: loaded (/etc/systemd/system/sspl-ll.service; disabled; vendor preset: disabled)
   Active: active (running) since Thu 2021-01-28 14:35:21 UTC; 14h ago
 Main PID: 11361 (sspl_ll_d)
   CGroup: /system.slice/sspl-ll.service
           ├─11361 /usr/bin/sspl_ll_d
           └─11364 /usr/bin/sspl_ll_d

Jan 29 05:19:30 ssc-vm-1919.colo.seagate.com sudo[244801]:  sspl-ll : TTY=unknown ; PWD=/ ; USER=root ; COMMAND=/sbin/smartctl...v/sda
Jan 29 05:19:30 ssc-vm-1919.colo.seagate.com sudo[244808]:  sspl-ll : TTY=unknown ; PWD=/ ; USER=root ; COMMAND=/sbin/smartctl...sdbn3
Jan 29 05:19:31 ssc-vm-1919.colo.seagate.com sudo[244928]:  sspl-ll : TTY=unknown ; PWD=/ ; USER=root ; COMMAND=/sbin/smartctl...v/sda
Jan 29 05:19:31 ssc-vm-1919.colo.seagate.com sudo[244971]:  sspl-ll : TTY=unknown ; PWD=/ ; USER=root ; COMMAND=/sbin/smartctl...sdbn3
```

<br>

**How to run sanity test for SSPL**

```
/opt/seagate/cortx/sspl/bin/sspl_setup test --config [<global_config_url>] --plan [sanity|alerts|self_primary|self_secondary]
```

Test cases will be executed successfully only for enabled sensors, it depends on the platform type. Otherwise skipped.

Note: On VM, we can enable all tests by providing `-Sr 5u84` and `-St physical` during sspl_dev_deploy execution. That will override config in /etc/sspl_sampl_global_conifg.yaml

**How to enable DEBUG mode for SSPL**

We can set SSPL log_level to DEBUG using ConfStore CLI.

```
# url=yaml:///etc/sspl.conf
# conf $url set "SYSTEM_INFORMATION>log_level=DEBUG"
# conf $url get "SYSTEM_INFORMATION>log_level"
["DEBUG"]
```

Alternatively, set log_level in /etc/sspl.conf. Once done, restart SSPL to see the impact on SSPL log.

<br>

**STEP 4: Join cluster on node1**

```/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster --nodes node2,node3```

<br><br><br><br>