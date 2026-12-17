# AWS VPC Peering and Bastion Host Project

## Project Overview

This project demonstrates how to connect two Amazon Virtual Private
Clouds (VPCs) using VPC Peering and securely access an EC2 instance in a
private subnet through a Bastion Host.

The goal is to practise AWS networking, routing, and secure access to
private resources.

## Architecture

``` text
                 Internet
                    |
             Internet Gateway
                    |
             VPC 1 (Public)
                    |
               Bastion Host
                    |
              VPC Peering
                    |
             VPC 2 (Private)
                    |
               Private EC2
```

## AWS Services and Components

-   Amazon VPC
-   Amazon EC2
-   VPC Peering
-   Internet Gateway
-   Public and private subnets
-   Route tables
-   Security groups

## Implementation Steps

1.  Created two separate VPCs.
2.  Created the required public and private subnets.
3.  Launched an EC2 instance to act as the Bastion Host in the public
    subnet.
4.  Launched an EC2 instance in the private subnet.
5.  Created a VPC Peering connection between the two VPCs.
6.  Accepted the peering request and verified that the connection became
    active.
7.  Added the required routes to the route tables on both sides.
8.  Configured security groups to allow only the required traffic.
9.  Connected to the Bastion Host.
10. Used the Bastion Host to connect to the private EC2 instance.
11. Verified connectivity.

## Project Flow

**Local computer → Bastion Host (public EC2) → Private EC2**

The VPC Peering connection provides private network communication
between the two VPCs when routing and security rules are configured
correctly.

## Key Learnings

-   Understanding public and private subnets.
-   Using a Bastion Host to access a private EC2 instance.
-   Creating and accepting a VPC Peering connection.
-   Configuring route tables for VPC-to-VPC communication.
-   Configuring security groups for controlled access.

## Screenshots

Add your project screenshots to the `screenshots/` folder and list them
here.

Suggested screenshots:

1.  VPC 1 details
2.  VPC 2 details
3.  Bastion Host EC2 instance
4.  Private EC2 instance
5.  Active VPC Peering connection
6.  Route tables showing peering routes
7.  Terminal showing connection to the Bastion Host
8.  Terminal showing connection from the Bastion Host to the private EC2
    instance
9.  VPC Resource Map

## Conclusion

Successfully configured VPC Peering between two AWS VPCs and accessed a
private EC2 instance through a Bastion Host. This project provided
hands-on practice with AWS networking and secure access to private
resources.
