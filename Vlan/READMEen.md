🇬🇧 English

Description

A networking lab developed in Cisco Packet Tracer, where a local network is configured with two VLANs (Virtual Local Area Networks) to segment devices and separate network traffic.

Objectives

Understand how VLANs work.

Create and configure two VLANs on a switch.

Assign switch ports to different VLANs.

Test connectivity between devices.

Understand local network segmentation.

Tools Used

Cisco Packet Tracer

Cisco switches

End devices (PCs)

Cisco IOS CLI

Procedure

1. Create the VLANs

Two VLANs are created on the switch to separate devices into different network segments.

enable
configure terminal
vlan 10
name VLAN10
exit
vlan 20
name VLAN20
exit

2. Assign the ports

Switch ports are configured to belong to their corresponding VLAN.

interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit

interface range fa0/3-4
switchport mode access
switchport access vlan 20
exit

3. Verify the configuration

Check that both VLANs have been created and that the ports are correctly assigned.

show vlan brief

Results

The local network is successfully segmented into two independent VLANs, allowing devices to be grouped and network traffic to be separated at Layer 2.

Devices belonging to different VLANs cannot communicate directly without inter-VLAN routing.

Skills Acquired

Network segmentation using VLANs.

Basic Cisco switch configuration.

VLAN port assignment.

Cisco IOS command-line interface.

Network connectivity verification and troubleshooting.

Disclaimer: This project was developed for educational purposes using Cisco Packet Tracer.
