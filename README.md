# 3-tier-architecture-aws

1️⃣ Project Title
Design and Implementation of 3-Tier Architecture in AWS Cloud

2️⃣ Platform Used
Amazon Web Services (AWS)

3️⃣ WHAT this project is
This project creates a 3-tier architecture using three EC2 instances:

Frontend Server – user interface
Application Server – business logic
Database Server – data storage

All servers are:

Inside one VPC
Inside one Availability Zone
Connected using three different route tables

4️⃣ WHY this project is needed
To separate frontend, logic, and database
To improve security
To follow real-world cloud architecture
To learn VPC, subnet, routing, and EC2 communication

5️⃣ AWS SERVICES USED
Purpose	AWS Service
Network	VPC
Routing	Route Tables (3)
Compute	EC2 (3 instances)
Internet	Internet Gateway
Private Internet	NAT Gateway
Security	Security Groups

6️⃣ ARCHITECTURE DESIGN (SIMPLE)
VPC Details
VPC CIDR: 10.0.0.0/16
Availability Zone: One (example: ap-south-1a)

7️⃣ SUBNET DESIGN (Same AZ)
Tier	Subnet Type	CIDR
Frontend	Public Subnet	10.0.1.0/24
Application	Private Subnet	10.0.2.0/24
Database	Private Subnet	10.0.3.0/24

8️⃣ ROUTE TABLE DESIGN (VERY IMPORTANT)
🛣️ Route Table 1 – Frontend (Public)

Attached to Public Subnet

Routes:
10.0.0.0/16 → local
0.0.0.0/0 → Internet Gateway
Used by: Frontend EC2

🛣️ Route Table 2 – Application (Private)
Attached to App Subnet
Routes:
10.0.0.0/16 → local
0.0.0.0/0 → NAT Gateway
Used by: Application EC2

🛣️ Route Table 3 – Database (Private)
Attached to DB Subnet

Routes:
10.0.0.0/16 → local
Used by: Database EC2

9️⃣ EC2 INSTANCE DETAILS
🖥️ Frontend Server

Subnet: Public
Public IP: Yes
Software: Apache / Nginx
Purpose: Show website UI

⚙️ Application Server
Subnet: Private
Public IP: No
Software: Backend app (Java / Python)

Purpose: Business logic

🗄️ Database Server
Subnet: Private

Public IP: No
Software: MySQL
Purpose: Store data

10️⃣ SECURITY GROUP RULES
From	To	Port
Internet	Frontend	80 / 443
Frontend	App	App port
App	Database	3306
11️⃣ HOW TRAFFIC FLOWS
User → Frontend EC2
Frontend → Application EC2
Application → Database EC2
Response goes back same way

12️⃣ HOW TO CREATE THIS (SHORT STEPS)

Create VPC

Create 3 subnets (same AZ)

Create Internet Gateway

Create NAT Gateway

Create 3 Route Tables

Launch 3 EC2 instances

Configure Security Groups

