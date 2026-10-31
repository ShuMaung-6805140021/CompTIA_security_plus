# Live Migration of Virtual Machines

## Definition

Live Migration is the process of moving a running virtual machine (VM) from one physical host server to another with little or no downtime.

The virtual machine continues running during the migration, allowing users to continue accessing its services with minimal interruption.

## How Does Live Migration Work?

1. A virtual machine is running on Physical Host A.
2. The hypervisor prepares to move the VM to Physical Host B.
3. The VM's memory, CPU state, and other necessary information are transferred.
4. The VM resumes running on Physical Host B.
5. Users experience little or no service interruption.

## Why Do We Use Live Migration?

1. **Hardware Maintenance:** Move VMs before performing maintenance on a physical server.
2. **Load Balancing:** Distribute workloads across multiple physical hosts.
3. **High Availability:** Move workloads away from a host experiencing potential problems.
4. **Resource Optimization:** Move VMs to hosts with more available resources.
5. **Minimize Downtime:** Keep services running during migration.

## Example

Imagine a company has two physical servers:

- **Server A:** Running a database virtual machine.
- **Server B:** Has more available resources.

Server A needs maintenance.

Instead of shutting down the database VM, the administrator uses Live Migration to move it to Server B.

The database service can continue operating with minimal interruption.

## Live Migration vs. Cold Migration

| Feature              | Live Migration                 | Cold Migration     |
| -------------------- | ------------------------------ | ------------------ |
| VM status            | Running                        | Powered off        |
| Downtime             | Little or none                 | Required           |
| Service interruption | Minimal                        | More noticeable    |
| Use case             | Maintenance and load balancing | Planned relocation |

## Important Exam Points (CompTIA Security+)

- **Live Migration:** Moving a running VM between physical hosts with minimal downtime.
- **Hypervisor:** Software that creates and manages virtual machines.
- **Physical Host:** The physical server that runs virtual machines.
- **Downtime:** The period when a service is unavailable.

## Easy Way to Remember

Live Migration = Moving a running VM from one physical server to another without shutting it down.
