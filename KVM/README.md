Here are the common virsh commands organized into tables. Use -c qemu:///system (or run as root) when managing system-level KVM/QEMU virtual machines.

### Connection & Inspection

|Task|Command|Notes|
|:-|:-|:-|
|List running VMs|virsh list|Shows active domains, IDs, states|
|List all VMs|virsh list --all|Includes shut-off and paused VMs|
|Connect to system daemon|virsh -c qemu:///system <cmd>|Targets system-wide libvirtd / virtqemud|
|Show VM details|virsh dominfo <vm-name>|Displays UUID, state, CPU, memory, autostart|
|Check VM state|virsh domstate <vm-name>|Outputs running, shut off, paused, etc.|
|List VM disks|virsh domblklist <vm-name> --details|Shows target device (vda, sda) and source path|
|Export VM XML|virsh dumpxml <vm-name> > <vm-name>.xml|Saves domain configuration to a file|

### Lifecycle & Console

|Task|Command|Notes|
|:-|:-|:-|
|Start VM|virsh start <vm-name>|Boots a defined VM|
|Graceful shutdown|virsh shutdown <vm-name>|Sends ACPI shutdown signal to guest OS|
|Reboot VM|virsh reboot <vm-name>|Requests a guest OS reboot|
|Force power-off|virsh destroy <vm-name>|Immediate power cut; may risk guest data|
|Pause / Resume|virsh suspend <vm-name> / virsh resume <vm-name>|Freezes and resumes guest vCPUs in memory|
|Save / Restore state|virsh save <vm-name> <file> / virsh restore <file>|Dumps VM RAM/state to disk and restores it|
|Autostart on boot|virsh autostart <vm-name>|Add --disable to turn off autostart|
|Open text console|virsh console <vm-name>|Press Ctrl + ] to detach|

### Configuration, Snapshots & Cleanup

|Task|Command|Notes|
|:-|:-|:-|
|Edit VM XML|virsh edit <vm-name>|Opens domain XML in $EDITOR and validates|
|Set vCPUs|virsh setvcpus <vm-name> <N> --live --config|Adjusts active and persistent vCPU count|
|Set memory|virsh setmem <vm-name> <size> --live --config|Accepts size units (e.g., 4G, 2048M)|
|Create snapshot|virsh snapshot-create-as <vm-name> <snap>|Add --description "..." for notes|
|List snapshots|virsh snapshot-list <vm-name>|Shows existing snapshot names and states|
|Revert snapshot|virsh snapshot-revert <vm-name> <snap>|Restores VM to a saved snapshot|
|Delete snapshot|virsh snapshot-delete <vm-name> <snap>|Removes a snapshot|
|Undefine VM|virsh undefine <vm-name>|Removes VM config; add --remove-all-storage to delete disks|

### Virtual Networks

|Task|Command|Notes|
|:-|:-|:-|
|List virtual networks|virsh net-list --all|Shows active and inactive libvirt networks|
|Start virtual network|virsh net-start default|Starts the default NAT network|
|Autostart network|virsh net-autostart default|Starts network when libvirt daemon starts|
|Show DHCP leases|virsh net-dhcp-leases default|Lists guest MACs, IPs, and hostnames|
