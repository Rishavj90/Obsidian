[[Multithreading]]

```mermaid
  

flowchart LR

A(["JAVA MULTITHREADING"])

  

A --> B["1. Introduction"]

A --> C["2. Creating Threads"]

A --> D["3. Thread Life Cycle"]

A --> E["4. Thread Priorities"]

A --> F["5. Synchronization"]

A --> G["6. Inter-Thread Communication"]

A --> H["7. Thread Class Methods"]

A --> I["8. Runnable Interface"]

A --> J["9. Revision & Key Concepts"]

  

%% INTRODUCTION

B --> B1["Thread: Lightweight execution unit"]

B --> B2["Process vs Thread"]

B --> B3["Concurrency"]

B --> B4["Parallelism"]

B --> B5["Why Multithreading?"]

B --> B6["Risks and Costs"]

  

B2 --> B21["Process: Independent address space"]

B2 --> B22["Thread: Shares process memory"]

B21 --> B23["Higher overhead"]

B22 --> B24["Lower overhead"]

B3 --> B31["Overlapping task progress"]

B4 --> B41["Simultaneous execution on multiple cores"]

B5 --> B51["Responsiveness"]

B5 --> B52["Resource Sharing"]

B5 --> B53["Throughput"]

B5 --> B54["CPU Utilization"]

B5 --> B55["Task Separation"]

B6 --> B61["Race Conditions"]

B6 --> B62["Deadlocks"]

B6 --> B63["Visibility Problems"]

  

%% THREAD CREATION

C --> C1["Extending Thread"]

C --> C2["Implementing Runnable"]

C --> C3["Thread.start()"]

C --> C4["Thread.run()"]

  

C1 --> C11["Override run()"]

C1 --> C12["Create Thread subclass"]

C1 --> C13["Call start()"]

C2 --> C21["Implement run()"]

C2 --> C22["Pass task to Thread"]

C2 --> C23["Call start()"]

C2 --> C24["Can use Lambda"]

C3 --> C31["Starts new execution path"]

C3 --> C32["JVM invokes run()"]

C4 --> C41["Ordinary method call"]

C4 --> C42["Does not create new thread"]

  

C --> C5["Thread vs Runnable"]

C5 --> C51["Thread: Task and execution coupled"]

C5 --> C52["Runnable: Task separated from execution"]

C5 --> C53["Runnable generally preferred"]

C --> C6["Two Threads Example"]

C6 --> C61["First Task"]

C6 --> C62["Second Task"]

C6 --> C63["Output order not guaranteed"]

  

%% LIFECYCLE

D --> D1["NEW"]

D --> D2["RUNNABLE"]

D --> D3["BLOCKED"]

D --> D4["WAITING"]

D --> D5["TIMED_WAITING"]

D --> D6["TERMINATED"]

  

D1 -->|"start()"| D2

D2 -->|"Needs monitor lock"| D3

D3 -->|"Acquires lock"| D2

D2 -->|"wait() / join()"| D4

D4 -->|"Notification / target ends"| D2

D2 -->|"sleep() / timed wait() / timed join()"| D5

D5 -->|"Timeout / notification"| D2

D2 -->|"run() completes / uncaught failure"| D6

  

D --> D7["Important Distinctions"]

D7 --> D71["sleep(): Does not release lock"]

D7 --> D72["wait(): Releases monitor"]

D7 --> D73["join(): Waits for another thread"]

D7 --> D74["Terminated thread cannot restart"]

  

%% PRIORITY

E --> E1["MIN_PRIORITY = 1"]

E --> E2["NORM_PRIORITY = 5"]

E --> E3["MAX_PRIORITY = 10"]

E --> E4["setPriority()"]

E --> E5["getPriority()"]

E --> E6["Scheduling Hint"]

E6 --> E61["No execution guarantee"]

E6 --> E62["Depends on JVM and OS"]

E6 --> E63["Cannot exceed thread-group maximum"]

  

%% SYNCHRONIZATION

F --> F1["Shared Resources"]

F --> F2["Race Condition"]

F --> F3["Synchronized Method"]

F --> F4["Synchronized Block"]

F --> F5["Instance Lock vs Class Lock"]

F --> F6["Deadlock"]

F --> F7["Volatile"]

  

F1 --> F11["Multiple threads access shared data"]

F2 --> F21["Read → Modify → Write"]

F2 --> F22["Conflicting updates"]

F3 --> F31["Uses object's intrinsic monitor"]

F4 --> F41["Protects critical section"]

F4 --> F42["Shared private lock object"]

F5 --> F51["Instance method locks this"]

F5 --> F52["Static method locks Class object"]

F6 --> F61["Thread A holds Lock 1"]

F6 --> F62["Thread A waits for Lock 2"]

F6 --> F63["Thread B holds Lock 2"]

F6 --> F64["Thread B waits for Lock 1"]

F6 --> F65["Circular waiting"]

F6 --> F66["Prevention: Consistent lock order"]

F6 --> F67["Keep critical sections small"]

F7 --> F71["Visibility guarantee"]

F7 --> F72["Ordering guarantee"]

F7 --> F73["Does not make count++ atomic"]

  

F --> F8["Synchronization Benefits"]

F8 --> F81["Mutual Exclusion"]

F8 --> F82["Visibility"]

F8 --> F83["Happens-Before Relationship"]

  

%% COMMUNICATION

G --> G1["wait()"]

G --> G2["notify()"]

G --> G3["notifyAll()"]

G --> G4["Producer-Consumer"]

G --> G5["wait() vs sleep()"]

G --> G6["Higher-Level Utilities"]

  

G1 --> G11["Releases monitor and waits"]

G2 --> G21["Wakes one waiting thread"]

G3 --> G31["Wakes all waiting threads"]

G4 --> G41["Producer creates item"]

G4 --> G42["Checks slot availability"]

G4 --> G43["Places item in shared slot"]

G4 --> G44["Sets available = true"]

G4 --> G45["Calls notifyAll()"]

G4 --> G46["Consumer removes item"]

G4 --> G47["Sets available = false"]

G4 --> G48["Calls notifyAll()"]

G5 --> G51["wait(): Releases monitor"]

G5 --> G52["sleep(): Retains monitor"]

G5 --> G53["wait(): Object method"]

G5 --> G54["sleep(): Static Thread method"]

G6 --> G61["BlockingQueue"]

G6 --> G62["CountDownLatch"]

G6 --> G63["Semaphore"]

G6 --> G64["Condition"]

  

G --> G7["Important Rule"]

G7 --> G71["Must own the object's monitor"]

G7 --> G72["Use while instead of if"]

G7 --> G73["Handle spurious wakeups"]

G7 --> G74["Notified thread must reacquire lock"]

  

%% THREAD METHODS

H --> H1["Execution"]

H --> H2["Waiting"]

H --> H3["Identification"]

H --> H4["Status"]

H --> H5["Interruption"]

H --> H6["Daemon"]

  

H1 --> H11["start()"]

H1 --> H12["run()"]

H2 --> H21["sleep()"]

H2 --> H22["join()"]

H2 --> H23["yield()"]

H3 --> H31["currentThread()"]

H3 --> H32["getName() / setName()"]

H3 --> H33["getPriority() / setPriority()"]

H4 --> H41["isAlive()"]

H4 --> H42["getState()"]

H4 --> H43["isDaemon()"]

H5 --> H51["interrupt()"]

H5 --> H52["isInterrupted()"]

H5 --> H53["interrupted()"]

H5 --> H54["Cooperative Cancellation"]

H5 --> H55["Restore interrupt status when needed"]

H6 --> H61["setDaemon(true/false)"]

H6 --> H62["Set before start()"]

  

H --> H7["Deprecated Methods"]

H7 --> H71["stop()"]

H7 --> H72["suspend()"]

H7 --> H73["resume()"]

H7 --> H74["Avoid using them"]

  

%% RUNNABLE

I --> I1["Functional Interface"]

I --> I2["run() Method"]

I --> I3["Lambda Expression"]

I --> I4["ExecutorService"]

I --> I5["Advantages"]

  

I1 --> I11["java.lang package"]

I1 --> I12["Represents a task"]

I2 --> I21["No return value"]

I2 --> I22["No checked exceptions declared"]

I3 --> I31["Concise task definition"]

I4 --> I41["Thread Pool"]

I4 --> I42["submit()"]

I4 --> I43["shutdown()"]

I4 --> I44["Reuses worker threads"]

I5 --> I51["Task-execution separation"]

I5 --> I52["Supports inheritance"]

I5 --> I53["Reusable design"]

I5 --> I54["Works with executors"]

  

%% REVISION

J --> J1["Common Mistakes"]

J --> J2["Core Concepts"]

J --> J3["Best Practices"]

  

J1 --> J11["Calling run() instead of start()"]

J1 --> J12["Restarting same Thread"]

J1 --> J13["Assuming priority guarantees order"]

J1 --> J14["Unsynchronized shared data"]

J1 --> J15["Using if instead of while with wait()"]

J1 --> J16["Ignoring InterruptedException"]

J1 --> J17["Using deprecated thread methods"]

  

J2 --> J21["Thread"]

J2 --> J22["Runnable"]

J2 --> J23["Synchronization"]

J2 --> J24["Race Condition"]

J2 --> J25["Deadlock"]

J2 --> J26["Inter-Thread Communication"]

  

J3 --> J31["Prefer Runnable"]

J3 --> J32["Use ExecutorService"]

J3 --> J33["Protect shared mutable state"]

J3 --> J34["Use proper lock ordering"]

J3 --> J35["Handle interruption"]

J3 --> J36["Use higher-level concurrency utilities"]

  

%% STYLING

classDef root fill:#17365D,color:#fff,stroke:#10243A,stroke-width:3px

classDef section fill:#DCEBFA,color:#17365D,stroke:#3975A8,stroke-width:2px

classDef detail fill:#F3F6FA,color:#25364A,stroke:#8297AD

classDef warning fill:#FCE4D6,color:#9C3700,stroke:#D97941

classDef lifecycle fill:#E2F0D9,color:#245B20,stroke:#70AD47

  

class A root

class B,C,D,E,F,G,H,I,J section

class B6,F2,F6,H7,J1 warning

class D1,D2,D3,D4,D5,D6 lifecycle
```

