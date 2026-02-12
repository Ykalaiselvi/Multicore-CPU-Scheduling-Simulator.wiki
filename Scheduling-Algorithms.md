# Scheduling Algorithms

The simulator implements the following CPU scheduling algorithms:

## 1. FCFS (First Come First Serve)

Processes are executed in the order of their arrival time.
It is simple but may cause high waiting time.

## 2. SJF (Shortest Job First)

The process with the smallest burst time is executed first.
It reduces average waiting time but may cause starvation.

## 3. Priority Scheduling

Each process is assigned a priority.
Higher priority processes execute before lower priority ones.

## 4. Round Robin

Each process gets a fixed time quantum.
After the time slice expires, the process goes back to the ready queue.

## Performance Metrics

The simulator calculates:

* Waiting Time
* Turnaround Time
* Response Time
* CPU Utilization
* Throughput
