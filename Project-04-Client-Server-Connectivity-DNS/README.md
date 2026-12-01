Project 04 – Client/Server Network Connectivity and DNS Troubleshooting

Objective

Practice basic help desk network diagnostics by identifying a Windows Server computer, reviewing its network configuration, testing connectivity, and verifying DNS name resolution from both the server and a Windows 11 client.

Lab Environment

Virtualization: Oracle VirtualBox

Server: Windows Server 2025

Server hostname: HELPDESK-SRV01

Domain: adlab.test

Server IPv4 address: 10.0.2.10

Server DNS address: 127.0.0.1

Client: Windows 11 Help Desk Lab

Client domain account: ADLAB\amorgan

Diagnostic Commands

The following commands were used during the exercise:

Command

Purpose

hostname

Identifies the computer name.

whoami

Identifies the currently signed-in account.

ipconfig /all

Displays detailed network configuration.

ping 127.0.0.1

Tests the local TCP/IP network stack.

ping 10.0.2.10

Tests connectivity to the server's IPv4 address.

nslookup HELPDESK-SRV01

Tests DNS hostname resolution.

Exercise Steps

1. Identify the Server

On Windows Server 2025, I used hostname and whoami to identify the computer and signed-in account.

Results:

Computer name: HELPDESK-SRV01

Signed-in account: ADLAB\Administrator

2. Review Server Network Configuration

Used ipconfig /all to inspect the server's network settings.

Results:

IPv4 address: 10.0.2.10

DNS server: 127.0.0.1

The server uses its own local DNS service, which is important in an Active Directory environment.

3. Test Server Connectivity

Ran the following tests from the server:

ping 127.0.0.1

ping 10.0.2.10

Both tests completed successfully, with 4 packets sent and 4 received.

4. Test Client-to-Server Connectivity

Started the Windows 11 client VM and tested communication with the server using:

ping 10.0.2.10

The client successfully received replies from the server.

5. Verify DNS Resolution from the Client

Ran:

nslookup HELPDESK-SRV01

The client successfully resolved the server hostname to:

HELPDESK-SRV01.adlab.test

Results

The exercise successfully verified:

Server hostname and logged-in account identification.

Server IPv4 and DNS configuration.

Local network connectivity on the server.

Connectivity between the Windows 11 client and Windows Server.

DNS hostname resolution from both server and client.

No network configuration changes were required.

Troubleshooting Concepts Practiced

IP connectivity: Using ping to determine whether a device responds over the network.

DNS resolution: Using nslookup to check whether a hostname can be resolved.

Loopback address: Understanding that 127.0.0.1 refers to the local computer.

Active Directory DNS: Understanding why domain-connected computers rely on DNS to locate domain services.

Troubleshooting sequence: Checking basic network connectivity and name resolution before investigating a shared-folder or application issue.

Screenshots

Screenshots documenting the diagnostic process will be stored in the screenshots folder.
