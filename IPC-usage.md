# Available functions via SDK

1.  List of VMs on the host
2. Create new VM (parameters: RAM, CPU, Disk, Number of networks)
3. Stop VM
4. Start VM
5. Modify CPU on the halted VM
6. Modify RAM on the halted VM
7. Host's storage statistics
8. Host's RAM statistics
9. Host's CPU statistics

# Available URIs via REST API
#### List of all available URIs:
{+ GET+}: /api/v1

* Example: http://127.0.0.1:5000/api/v1

#### List of VMs on the host
{+ GET+}: /api/v1/pool/\<poolname\>/host/\<hostip\>/VM

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184/VM

#### Create new VM
{- POST-}: /api/v1/pool/\<poolname\>/host/\<hostip\>?new_vmname=\<new_vmname\>&new_ram=\<ram_count\>&new_cpu=\<cpu_count\>&disk_size=\<disk_size\>&number_nets=\<number_of_nets\>&first_net=\<first_net\>&second_net=\<second_net\>

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184?new_vmname=two&new_ram=2&new_cpu=2&disk_size=24&number_nets=2&first_net=eth0&second_net=eth1

#### Stop VM
{- POST-}: /api/v1/pool/\<poolname\>/host/\<hostip\>/VM/two/stop

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184/VM/two/stop

#### Start VM
{- POST-}: /api/v1/pool/\<poolname\>/host/\<hostip\>/VM/two/start

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184/VM/two/start

#### Modify CPU on halted VM
{- POST-}: /api/v1/pool/\<poolname\>/host/\<hostip\>/VM/\<vmname\>/CPU?new_cpu=\<count of cpu\>

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184/VM/one/CPU?new_cpu=2

#### Modify RAM on halted VM
{- POST-}: /api/v1/pool/\<poolname\>/host/\<hostip\>/VM/\<vmname\>/RAM?new_ram=\<count of ram in GB\>

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184/VM/one/RAM?new_ram=2

#### Storage statistics on the host
{+ GET+}: /api/v1/pool/\<poolname\>/host/\<hostip\>?report=storage

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184?report=storage

#### RAM statistics on the host
{+ GET+}: /api/v1/pool/\<poolname\>/host/\<hostip\>?report=ram

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184?report=ram

#### CPU statistics on the host
{+ GET+}: /api/v1/pool/\<poolname\>/host/\<hostip\>?report=cpu

* Example: http://127.0.0.1:5000/api/v1/pool/xenserver0/host/10.200.100.184?report=cpu