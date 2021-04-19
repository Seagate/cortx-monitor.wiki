# [Deferred]
Please refer -->   https://github.com/Seagate/cortx-monitor/wiki/Cortx-monitor-single-node-VM-provisioning-manual


# ECS Setup Guide:<br>

- Basically it forms one node connected to one enclosure type. So its supports only Single node setup. (Dual node deployment can not be possible)<br>
- We can join/scale-out RMQ cluster setup upto two nodes.<br> 

Clone SSPL repo on local<br>
Generate RPMS<br>
Install RPMS<br>

## Single Node Environment
> ECS --> sudo /opt/seagate/cortx/sspl/sspl_init<br>

Note: <br>
By default, it will initialize SSPL for ECS.<br>
For EES, we must specify the product name. sudo /opt/seagate/cortx/sspl/sspl_init -p EES

## Scale Out Environment - ECS only
Requirement: Minimum 2 nodes<br>
<br>
With two nodes, (Making node-2 to use existing RMQ cluster of node-1)<br>
> On node-1 --> sudo /opt/seagate/cortx/sspl/sspl_init<br>
> On node-2 --> sudo /opt/seagate/cortx/sspl/sspl_init -p ECS -c **false** -n ssc-vm-0205<br>

With three nodes, (Making node-3 to use existing RMQ cluster of node- 1&2)<br>
> On node-1 --> sudo /opt/seagate/cortx/sspl/sspl_init -p ECS -c **true** -n ssc-vm-0205,ssc-vm-0632<br>
> On node-2 --> sudo /opt/seagate/cortx/sspl/sspl_init -p ECS -c **true** -n ssc-vm-0205,ssc-vm-0632<br>
> On node-3 --> sudo /opt/seagate/cortx/sspl/sspl_init -p ECS -c **false** -n ssc-vm-0205,ssc-vm-0632<br>

p - product<br>
c - create/use cluster with RMQ nodes<br>
n - nodes added in RMQ cluster<br>
ssc-vm-0205, ssc-vm-0632 are my node 1 & 2 names respectively.<br>
<br>

# SSPL Sanity Test

Run sanity on a node where RMQ is required,
> ./run_tests.sh                     # or<br>
> /opt/seagate/cortx/sspl/bin/sspl_test sanity<br>

Run sanity on a node where RMQ is **not** required,
> ./run_tests.sh test avoid_rmq      # or<br>
> /opt/seagate/cortx/sspl/bin/sspl_test sanity avoid_rmq