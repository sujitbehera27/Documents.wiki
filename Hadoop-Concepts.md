### Problems with Traditional Large-Scale Computation
Traditionally, computation has been processor-bound
* Relatively small amounts of data
* Significant amount of complex processing performed on that data
* For decades, the primary push was to increase the computing
  power of a single machine
* Faster processor, more RAM

### problems with Distributed Systems
*  Moore’s Law: roughly stated, processing power doubles every
two years
*  Even that hasn’t always proved adequate for very CPU-intensive
jobs
*  Distributed systems evolved to allow developers to use multiple
machines for a single job
  * MPI
  * PVM
  * Condor
* Programming for traditional distributed systems is complex
  * Data exchange requires synchronization
  * Finite bandwidth is available
  * Temporal dependencies are complicated
  * It is difficult to deal with partial failures of the system
  * Developers spend more time designing for failure than they
    do actually working on the problem itself
  * Typically, data for a distributed system is stored on a SAN
  * At compute time, data is copied to the compute nodes.
  * Fine for relatively limited amounts of data

### The Motivation For Hadoop
*  **Partial Failure Support**:The system must support partial failure
  * Failure of a component should result in a graceful degradation of
application performance
  * Not complete failure of the entire system
*  **Data Recoverability:**If a component of the system fails, its workload should be
assumed by still-functioning units in the system
  * Failure should not result in the loss of any data
*  **Component Recovery:**If a component of the system fails and then recovers, it should
   be able to rejoin the system
  * Without requiring a full restart of the entire system
*  **Consistency:** Component failures during execution of a job should not affect
   the outcome of the job
   * Adding load to the system should result in a graceful decline in
   performance of individual jobs
   * Not failure of the system
*  **Scalability:**Increasing resources should support a proportional increase in
   load capacity
### Core Hadoop Concepts 
*  Applications are written in high-level code
  * Developers do not worry about network programming, temporal
dependencies etc
*  Nodes talk to each other as little as possible
  * Developers should not write code which communicates between
nodes
  * ‘Shared nothing’ architecture
*  Data is spread among machines in advance
  * Computation happens where the data is stored, wherever
possible
  * Data is replicated multiple times on the system for increased
availability and reliability
*  When data is loaded into the system, it is split into ‘blocks’
  * Typically 64MB or 128MB
*  Map tasks (the first part of the MapReduce system) work on
relatively small portions of data
  * Typically a single block
*  A master program allocates work to nodes such that a Map task
will work on a block of data stored locally on that node
  * Many nodes work in parallel, each on their own part of the overall
dataset
**Fault Tolerance:**
If a node fails, the master will detect that failure and re-assign the
work to a different node on the system
*  Restarting a task does not require communication with nodes
working on other portions of the data
*  If a failed node restarts, it is automatically added back to the
system and assigned new tasks
*  If a node appears to be running slowly, the master can
redundantly execute another instance of the same task
  * Results from the first to finish will be used
**Layers**
* Data integration
* Data processing
* Workflow scheduling
* Monitoring