In software design phase, input is Software Requirement Specification and the output is Software Design Document (SDD).

**Characteristics of a good SDD**
- The SDD must contain all the requirement from SRS.
- The design document must be readable, easy to understand and maintainable.
- It must describe a complete picture of data, functional and behavioural domain.

It is a 3 step process:
1) Interface Design: We treat whole system as a black box and we see how it interacts with the environment and different inputs.
2) Architectural Design: We decide the major modules and how they'll share data etc. We concentrate on coupling and cohesion.
3) Detailed Design: Specs of all internal modules, their functions, processing methods, data structure etc.

==**Cohesion** measures how closely elements _within_ a single module work together on one clear task, while **coupling** measures how strongly _different_ modules depend on one another==. Good software design aims for **high cohesion** and **low coupling**.

#### Coupling

![[Pasted image 20261128183425.png]]

- Data Coupling: Modules communicate by passing data.
- Stamp Coupling: Modules communicate by passing data structures. Address is passed instead of data.
- Control Coupling: They communicate by using control flags.
- External Coupling: External to the software logic. Mostly because of hardware issue, e.g: data bus, CPU, etc.
- Common Coupling: Both works on same global data.
- Content Coupling: When one module is part or context of another module.

#### Cohesion
We mean the measure of the functional strength of the module.
High cohesion is desirable.

The best most desirable form is Function Cohesion and the worst form is Coincidental Cohesion.

- Coincidental Cohesion: Only relationship present in the module is coincidental.
- Logical Cohesion: Functions perform similar or slightly similar kind of operation.
- Temporal Cohesion: Functions are related by the fact that all the task must be executed in the same time span, so there is a flow control between the functions.
- Procedural Cohesion: Functions are related to each other through flow control i.e. they are the part of some algorithm. e.g.: one function checks the file access permission and other function opens the file.
- Communicational Cohesion: Different functions operate on the same data structure, e.g: push and pop.
- Sequential Cohesion: Functions are part of a sequence along with data dependency.
- Functional Cohesion: Different functions of a module cooperate with each other, performs a single function.

### Design Approach
There are two popular design approach using which design is done.
1) Top Down: In top down approach, the problem is divided into small number of programs according to user requirements and we repeat the process until the problem becomes so easy that we can solve it directly. It is more systematic and should be used in small to medium sized projects. Disadvantage is when the problem is very large and complex, we cannot understand the problem as a whole.
2) Bottom Up: We must solve the sub problems repeatedly up until the whole problem is solved. Disadvantage is that it has very complex architecture which makes it difficult to manage.

### Estimation Model
Here we try to estimate the time and the cost of the development.

Majorly estimation can be divided into 4 types:
1) Post Estimation
2) Base Estimation
3) Decomposition 
4) Empirical Model

**Post Estimation**
In case of friendly party and known technology, we do not estimate either the time and the cost, because we know that cost will support us as in every situation.

**Base Estimation**
In base estimation we predict the cost and the time of the entire project based on the experience that we have gained from our previous projects.

**Decomposition Based Estimation**
It is used for large projects where decomposition of the problem into the smaller problems is done, usually it is done in two ways:
1) Direct Estimation (White Box): Size Oriented Metrics (KLOC)
2) Indirect Estimation (Black Box): Function Oriented Metrices (FP)


#### Direct Estimation

![[Pasted image 20261129133703.png]]

![[Pasted image 20261129165521.png]]

![[Pasted image 20261129165647.png]]


### Indirect Estimation
Here we use functional points to estimate the cost of development. It accounts for the effort of the developer better.
![[Pasted image 20261129170147.png]]

![[Pasted image 20261129170602.png]]

![[Pasted image 20261129170758.png]]


### Empirical Method (COCOMO)
COCOMO Model (Construction Cost Model) is the most widely used estimation model.
There are three classes of software:
1) Organic (Application): Relatively small group work in a familiar environment to develop well understood application program, here a little innovation is required, constraints and deadlines are few and the environment is stable.
2) Semidetached (Utility): Project teams consists of mixture of experienced and inexperienced staffs. It is of medium size and some innovation is required, constraints and deadlines are moderate and the development environment is somewhat fluid.
3) Embedded (System): The software is highly coupled with the hardware, such as air traffic control, atm or weapon systems. The project team is large, a great deal of the innovation is required, constraints and deadlines are tight, the development environment consists of many complex interfaces, including those with h/w and with customer.

Types of COCOMO:
1) Basic COCOMO
2) Intermediate COCOMO
3) Detailed COCOMO


![[Pasted image 20261129172629.png]]


Intermediate COCOMO
![[Pasted image 20261129172730.png]]



![[Pasted image 20261129172839.png]]