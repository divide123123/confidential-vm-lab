# Exploring Memory Oversubscription for Confidential Virtual Machines on TEE-enabled Hosts

## Project Overview
This project aims to study the deployment and management of **Confidential Virtual Machines (CVMs)** on hosts that support **VM-level Trusted Execution Environments (TEEs)**, such as **Intel TDX** and **AMD SEV-SNP**. These technologies provide strong isolation and data confidentiality for virtual machines, but also introduce challenges in memory resource efficiency.

## Research Objectives
The main goal of this project is to experimentally launch multiple TEE-based confidential VMs on CloudLab hardware and explore the feasibility of **memory oversubscription strategies**. Specifically, we will evaluate system behavior under resource sharing, including:

- Performance overhead
- Security isolation guarantees
- Resource utilization efficiency

## Significance
This research will provide insights for the design of future **confidential cloud infrastructures**, balancing **security and resource efficiency**. The experiments conducted on CloudLab will leverage its **bare-metal access** and **flexible low-level configuration capabilities**, making it an ideal platform for studying CVM deployment and resource management strategies.

## Usage
- All experiments will be conducted on CloudLab's TEE-enabled nodes.  
- Scripts and notes (if any) related to deploying and testing CVMs can be added to this repository as the project progresses.
