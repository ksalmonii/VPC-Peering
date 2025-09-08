# VPC-Peering
VPC Peering Connection 
**VPC Peering Setup & Connectivity Test - Portfolio Documentation
1. Overview
Purpose: Enable communication between EC2 instances in VPC A and VPC B.
Use case: Internal service communication, shared resources, etc.
2. Architecture Diagram
3. VPC Details
VPC | CIDR Block | Region | Notes
--------|----------------|------------|------------------------
VPC A | 10.0.0.0/16 | us-east-1 | Source EC2 instance
VPC B | 172.31.0.0/16 | us-east-1 | Target EC2 instance
4. Steps to Set Up VPC Peering
1. Create VPC Peering Connection
- Go to VPC Dashboard -> Peering Connections -> Create Peering.
- Select VPC A as requester, VPC B as accepter.
2. Accept the Peering Request
- In VPC B, accept the peering connection.
3. Update Route Tables
- In VPC A: Add route to 172.31.0.0/16 via the peering connection.
- In VPC B: Add route to 10.0.0.0/16 via the peering connection.
- Note: Watch out for typos like 173.31.0.0/16!
4. Update Security Groups
- Allow inbound traffic from the peer VPC's CIDR block.
- Allow outbound traffic to the peer VPC's CIDR block.
5. Test Connectivity
- Use ping, curl, or nmap from EC2 in VPC A to EC2 in VPC B.
- Example:
ping 172.31.54.109
nc -zv 172.31.54.109 22
5. Troubleshooting
Common issues:
- Incorrect CIDR in route table (e.g., 173.31.x.x instead of 172.31.x.x)
- Missing security group rules
- NACLs blocking traffic
- Peering not accepted
**
