<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-private)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

Systems that hold sensitive data, such as databases and internal applications, rarely need to be reachable from the internet. This training project created a separate private area within an Amazon Web Services (AWS) network to keep internal systems away from public-facing ones.

I created the private subnet and gave it its own routing table with no path to the internet, so its systems could communicate only within the network. I also gave it a separate network access control list (ACL), so its traffic rules could be managed independently from the public area.

The isolation in this lab came from the routing, because the ACL was set to allow all traffic while I learned how its rules work. For a live system, I would restrict the ACL to the specific traffic each system needs.

Tools: AWS VPC, private and public subnets, route tables, network ACLs, internet gateway

---

## Creating a Private Subnet

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that lets me create my own isolated virtual network within AWS where I can launch and manage resources such as EC2 instances, databases, and load balancers. It gives me full control over networking components like IP address ranges, subnets, route tables, security groups, and network ACLs. Amazon VPC is useful because it allows me to securely design network architectures, control inbound and outbound traffic, isolate public and private resources, and connect to on-premises networks or other VPCs. This makes it essential for building secure, scalable, and well-structured cloud environments.

### How I used Amazon VPC in this project

In today’s project, I used Amazon VPC to build a structured and secure network environment from scratch. I created a custom VPC, then set up public and private subnets to separate internet-facing resources from internal ones. I configured route tables, an internet gateway, to control traffic flow, and applied security groups and network ACLs to manage access at both the instance and subnet levels. Using Amazon VPC allowed me to practice real-world network segmentation, security controls, and traffic management as part of the lab.

### One thing I didn't expect in this project was...

One thing I didn’t expect in this project was how strict and order-dependent Network ACL rules are. Unlike security groups, NACLs evaluate rules in numerical order and stop at the first match, which made rule planning more important than I initially thought. This became clear during testing when traffic was blocked even though an allow rule existed lower in the list, helping me better understand how subnet-level security really works in a VPC.

### This project took me...

This project took me around 1-2 hours to complete. That I have setup the VPC and Public subnet, security group, NACL, configuring route tables, gateways, and security rules, testing connectivity, and troubleshooting issues like Network ACL behavior to make sure everything worked as expected.

---

## Private vs Public Subnets

The main difference between private and public subnets is internet accessibility:

Public subnets have a route to an internet gateway, allowing resources like web servers to communicate directly with the internet. They’re ideal for resources that need to be publicly accessible.

Private subnets do not have a direct route to the internet, so resources like databases or backend servers remain isolated and protected from external access. They can still communicate with other resources in the VPC or access the internet indirectly via a NAT gateway.

In short, public subnets are internet-facing, while private subnets are internal and secure.

Private subnets exist to isolate sensitive or internal resources from direct access to the internet. They’re used for things like databases, backend servers, or internal services that don’t need to be publicly accessible. By keeping these resources in a private subnet, you reduce exposure to attacks, enhance security, and control how traffic flows in and out of your network. Private subnets can still communicate with other resources in the VPC or access the internet indirectly through a NAT gateway, allowing updates or outbound connections without exposing them publicly.

Private and public subnets cannot share direct internet access. A public subnet has a route to the internet gateway, so resources in it can communicate directly with the internet. A private subnet, however, does not have this route and cannot access the internet directly. This separation ensures that sensitive resources in private subnets remain isolated and protected, even though both subnets can still communicate internally within the VPC.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, my private subnet is associated with the VPC’s main route table. This default route table includes a route for internal VPC traffic (local) but does not have a route to the internet gateway, which keeps the subnet private until I explicitly create and associate a separate private route table.

I’m setting up a new route table for the private subnet to separate its traffic rules from the public subnet. Unlike the public subnet, the private subnet shouldn’t have a route to the internet gateway, so creating a dedicated private route table ensures that traffic stays internal or goes through a internet gateway if internet access is needed, keeping sensitive resources secure.

My private subnet’s route table allows internal VPC traffic only. This means resources in the private subnet can communicate with other subnets, instances, and VPC services, but cannot send traffic directly to the internet. If internet access is needed, it must go through a internet gateway in a public subnet, ensuring the private subnet remains secure while still allowing outbound connections when necessary.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

The NACL associated with my private route subnet by default is jhulz-ACL-Private (acl-01a0d4bf71aefd19f). This NACL controls the inbound and outbound traffic for the private subnet, providing subnet-level security.

I set up a new Network ACL for the private subnet to add an extra layer of security and control over traffic at the subnet level. This allows me to explicitly define which inbound and outbound traffic is allowed or denied for resources that should not be directly accessible from the internet. By using a dedicated NACL, I can restrict unnecessary ports, limit exposure to internal-only traffic, and align the subnet with the principle of least privilege. This also helps me clearly separate security rules between public and private subnets during the lab, making the network design more structured and easier to troubleshoot.

In my new Network ACL for the private subnet, I configured simple allow/deny rules.
For inbound rules, I added rule 100 to allow all traffic (all protocols and ports) from 0.0.0.0/0, followed by the default * rule that denies all traffic to ensure anything not explicitly allowed is blocked.
For outbound rules, I used the same approach: rule 100 allows all outbound traffic to 0.0.0.0/0, and the default * rule denies everything else.
This setup helps me clearly see how NACL rule ordering works during the lab while still maintaining a default-deny baseline.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-private_1ed2cb07)

---
# Conclusion

This project showed me that a subnet isn't private because of its name. It's private because its route table has no path to an internet gateway. Giving it a dedicated route table also means that a later change to the public routes won't expose internal systems by accident.

I also learned that having a security control isn't the same as using it well. Network ACL rules are checked in number order and stop at the first match, so an early rule that allows everything makes the final deny rule ineffective. When reviewing a network, I would read the rules themselves, not just confirm that an ACL exists.

My next step would be to replace the allow-all rules with specific ones, then test both permitted and blocked connections. I would also use VPC Flow Logs to confirm that the results match the design.
---
