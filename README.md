# VPN_Lab
<a href="https://seedsecuritylabs.org/Labs_20.04/Networking/VPN_Tunnel/"> SEED Labs' VPN Tunneling Lab </a>

A VPN is a private network built over the internet allowing users to securely communicate as though they were on a isolated private network.

## Objective
The objective of this lab was to learn how a VPN works and see how a common VPN type is built overtop the transport layer. This did not encrypt the traffic

## Tools
- SEED Labs Ubuntu-20.04 Virtual Machine
- Files provided by SEED Labs (VPN Client and VPN Server)

## Tasks

### Task 1 Prevent packets from being successfully sent without VPN

<img width="975" height="841" alt="image" src="https://github.com/user-attachments/assets/a7b0402b-9a2a-41f7-96af-2e84bd2afdb3" />
<img width="975" height="841" alt="image" src="https://github.com/user-attachments/assets/d3869ca2-5e88-4b7f-847b-f18ed9f34247" />
<img width="975" height="841" alt="image" src="https://github.com/user-attachments/assets/d62196e7-882b-45c7-9ee3-21c1c951db7a" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/10aa6354-2e50-495a-ae65-4fd7785afb04" />

Here I was trying to simulate the server running on a private network so I had to adjust the routing tables so that the user on an "outside" machine could not successfully send packets to the server.

### Task 2 Successfully send packets from Host machine via VPN tunnel to server
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/915f603e-6748-4fd1-b93f-588f0e54afae" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/02361fee-182f-4303-a50e-0664e9eb1276" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/d383cd38-8215-4a9b-95a7-2ec606466369" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/1059d467-8cc5-4b8b-9996-4c4a631a662b" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/30b07499-ab78-4f6e-8a24-b428d0d5230b" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/bd76c773-5575-4c31-bcb0-0012d8ba4af4" />


Here I ran the files from SEED Labs the VPN_Server and Client on their respective machines
and we can see the program indicate that it received packets from the VPN tunnel
