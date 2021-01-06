**SSPL Self Provisioning:**

Component: SSPL

System Supported: LDR_R2

Onward LDR_R2, SSPL can be deployed and initialized without hard dependencies like provisioner and HA.

Two steps to deploy and get SSPL in active state.

**STEP 1: Deploy SSPL (Dev Purpose Only)**

`sspl_dev_deploy.sh` takes care of consul, rabbitmq and SSPL RPMS installation and initialization. (Dev Purpose Only)

TODO: Need to update CORTX_MONITOR_BASE_URL with main branch
> CORTX_MONITOR_BASE_URL="https://raw.githubusercontent.com/mariyappanp/cortx-monitor/EOS-15396_self_prv"
> curl $CORTX_MONITOR_BASE_URL/low-level/files/opt/seagate/sspl/prerequisites/sspl_dev_deploy.sh -o sspl_dev_deploy.sh; chmod a+x sspl_dev_deploy.sh; 

Refer argument usage for better understanding
> ./sspl_dev_deploy.sh -h<br><br>
> >             [-V|--sspl_version  <LDR_R1, LDR_R2>]<br>
> >             [-N|--node  <Node name/id>]<br>
> >             [-A|--cntrlr_a  <controller A IP>]<br>
> >             [-B|--cntrlr_b  <controller B IP>]<br>
> >             [--Ap|--cntrlr_a_port  <controller A Port>]<br>
> >             [--Bp|--cntrlr_b_port  <controller B Port>]<br>
> >             [-U|--cntrlr_user   <username>]<br>
> >             [-P|--cntrlr_pass   <password>]<br>
> >             [--Ru|--rmq_user    <rabbitmq user>]<br>
> >             [--Rp|--rmq_passwd  <rabbitmq password>]<br>
> >             [--i|--bmc_ip   <bmc ip>]<br>
> >             [--u|--bmc_user   <bmc user>]<br>
> >             [--p|--bmc_pass   <bmc password>]<br>
> >             [-L|--local_rpms_path  <local rpms location>]<br>
> >             [-T|--taregt_build  <target build url>]<br>
> >             [--St|--storage_type   <storage type>]<br>
> >             [--Sr|--server_type    <server type>]<br>
> >             [--disable-sub-mgr]<br>
> >             [--standalone-installation]<br>
> >             [--cleanup]<br>
> >             [-h|--help]<br>

-P, --Rp, --p must be passed as encrypted text.

> ./sspl_dev_deploy.sh -L /opt/seagate/MYRPMS --Ru sspluser -U manage -P 'gAAAAABf9D_3hXXdUlQGz7JqRneRoxFfsqwsCMzptquAYfxoDLkACcvXQtBOVwbrArx9ir6Pe76tYVWhDng9E5kvKoD6S1TZzQ==' --disable-sub-mgr --standalone-installation -T http://cortx-storage.colo.seagate.com/releases/cortx_builds/centos-7.8.2003/542/ --St virtual --Sr virtual --Rp  'gAAAAABf9Lpu_GED1rL7u8l87wgPF8XiLiNZtjQvjroah2JBLVdT2pYLNPvEqNXkmoQBc3MgC3He0sdQIgheZTkvcGqdZuQZww=='


Building SSPL RPMS:
yum install -y git rpm-build autoconf automake libtool check-devel doxygen gcc openssl-devel graphviz python-pep8
mkdir SSPL
cd SSPL
git clone git@github.com:mariyappanp/cortx-monitor.git
cd cortx-monitor
cat VERSION    --> This should be 2.0.0 if not, checkout to correct repo
./jenkins/build.sh
mkdir /root/MYRPMS
scp /root/rpmbuild/RPMS/x86_64/* /root/MYRPMS
scp /root/rpmbuild/RPMS/noarch/* /root/MYRPMS

./sspl_dev_deploy.sh -V LDR_R2 -N srvnode-1 --Ru sspluser -A 10.0.0.2 -B 10.0.0.3 --Ap 80 --Bp 80 -U manage -P 'gAAAAABf9D_3hXXdUlQGz7JqRneRoxFfsqwsCMzptquAYfxoDLkACcvXQtBOVwbrArx9ir6Pe76tYVWhDng9E5kvKoD6S1TZzQ==' --Ru sspluser --Rp 'gAAAAABf9YcL7mFQT6ugQW7iSnmbmfQHTS8fqI3cyFPwI0TRRrYDvFhnK2vx6j-bH5CRcWo2EDER2XVqfbFbFWOIwoVqBhCLww==' -L /root/MYRPMS --standalone-installation --St 5u84 --Sr physical

<br><br>



**STEP 2: Setup SSPL**

/opt/seagate/cortx/sspl/bin/sspl_setup setup -p LDR_R2
<br><br>

**STEP 3: Join cluster on node1**

/opt/seagate/cortx/sspl/bin/sspl_setup join_cluster -n node2,node3
<br><br>