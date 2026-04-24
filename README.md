# Multi-Objective Task Scheduling in CloudSim

## Project Overview
This repository contains the Java implementation of a custom task scheduling simulation using the **CloudSim** framework. The project demonstrates how to initialize a federated cloud data center, provision heterogeneous Virtual Machines (VMs), and execute a batch of computational tasks (Cloudlets) using a multi-objective approach. 

This project was developed for the **Cloud Computing Tools and Techniques** course to analyze load distribution and compute times across varying infrastructure capacities.

## Architecture
The simulation builds a cloud environment with the following components:
* **Datacenter:** 1 Datacenter containing a physical host with 2000 MIPS processing power, 2048 MB RAM, and 1TB storage.
* **Datacenter Broker:** A custom broker that handles the mapping of Cloudlets to VMs.
* **Heterogeneous VMs:**
  * **VM 1:** High compute capacity (1000 MIPS) - Simulates a high-performance node.
  * **VM 2:** Low compute capacity (500 MIPS) - Simulates an energy-efficient/low-cost node.
* **Workload:** 10 independent Cloudlets, each requiring 40,000 Million Instructions (MI) to complete.

## Prerequisites
To run this project locally, you will need:
* **Java Development Kit (JDK):** Version 8 or higher.
* **CloudSim Library:** The standard `cloudsim-3.0.3.jar` (or equivalent) must be added to your project's build path/classpath.
* **IDE:** Eclipse, IntelliJ IDEA, or VS Code with the Java Extension Pack.

## How to Run
1. Clone this repository to your local machine.
2. Open the project in your preferred Java IDE.
3. Ensure the CloudSim JAR files are correctly linked in your `Libraries` or `Build Path`.
4. Run the `MultiObjectiveScheduler.java` file as a standard Java Application.

## Expected Output
Upon successful execution, the console will output the start and finish times for each scheduled task, demonstrating how the Time-Shared scheduling policy distributes the workload across the high-capacity and low-capacity virtual machines.

```text
========== SIMULATION RESULTS ==========
Cloudlet ID    STATUS    Data center ID    VM ID    Time    Start Time    Finish Time
    0          SUCCESS       2                 0        200       0.1           200.1
    1          SUCCESS       2                 1        400       0.1           400.1
    ...