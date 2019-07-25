# YOW! Melbourne 2017

[Program](http://melbourne.yowconference.com.au/program/)

## Thursday 30th November

### Lynn Langit / Denis Bauer - Cloud Data Pipelines for Genomics from a Bioinformatician and a Developer

9:00: Red Room

- genomic scale data pipelines
- genomic massively larger amount of data then youtube
- genome blueprint for every cell
- 1 in 3 people can bend thumb back
- 1 in 6 people hate coriander
- VCF data
- 3 billion in human genome
- spot the variant that is common amoundt all affected and absent in all unaffected
- building cloud data pipeline
- building machine learning pipeline
- visualising intermediate results
- VariantSpark on github: population scale clustering of genotype information
- supervised ML: wide random forests
- who is a hipster?
- hipster phenotype
- jupiter notebook in big data: latex  (mathematica notebooks legacy)
- databricks

### Tony Morris - Functional Programming in Aviation

10:30: Blue Room

- Ben Hutchinson: REA intro
- http://qfpl.io
- pilot logbook
- haskell
- lenses for querying and reporting
- http://logbook.aviation.tonymorris.net
- diagrammed: package to construct drawings from funtions


### Brian Beckman - Kalman Folding for the Brave and True

11:30 Blue Room

- clojure for the brave and true
- jupyter
- incrementally learning models through observations of data
- {state_estimate, observation} -> state_estimate
- Graham Hutton: fold theory
- wolfram language


### Phil Calçado - The Next Generation of Microservices

13:20: Red Room

- grpc
- newer protocols are opaque; harder for proxy to interrogate metadata
- makes it harder to replicate production environment when mesh only operates in prod, and is dymanic


### Simon Brown - Software Architecture for Developers

14:20: Red Room

- elastic leadersjip: manning
- C4
- structurizer
- [modular monolith](http://www.codingthearchitecture.com/presentations/sa2015-modular-monoliths)


### Julie Pitt - Machines that Learn Through Action: The Future of AI

15:40: Green Room

- bots learn through training/environment
- https://github.com/yakticus/YOW2017


### Olivier Deheurles / James Watson - Clustered Event-Driven Services

16:40: Red Room

- log based architecture
- can repro errors by replaying log
- include system time in entry as source of time later on
- size of the log affcts recovery time
- snapshotting or compaction to overcome
- distributed consensus problem
- raft
- favours consistency over availability (CAP theorm)
- copycat/atomix
- aeron
- suited for real time decision making systems
- http://weareadaptive.com/blog


### Dave Farley - Taking Back “Software Engineering”: Craftsmanship is insufficient

17:45: Red Room

- [asdf](https://github.com/asdf-vm/asdf): josh price
- all enginring is not the same
- engineering: iterative, employs feedback, incremental, experimental, empirical



## Friday 1st December

### Gregor Hohpe - Enterprise Architecture = Architecting the Enterprise?

9:00: Red Room

- 39 things 1 architect knows book
- the purpose of ea
- buesiness + it architecture
- the glue
- cio = carrer is over
- eenterprise architecture as strategy book
- four operating models: coordination, unification, diversification, replication
- just enough software architecture book


### Joshua Kerievsky - Modern Agile

10:30: Red Room

- storycoaster
- 4 principles
- make people awesome: customer/colleagues
- make safety a prerequisite
- experiment and learn rapidly
- deliver value continuously
- agile: having a quick resourceful and adaptable character
- sense and respond book
- badass: making users awesome: kathy sierra
- etsy: thee armed sweater award
- project aristotle at google
- tailboarding: safety practice
- retrospective timeline: continuous, column for each day
- the modern agile show

- refactoring to patterns book

### Steve Freeman - Test Driven Development: That’s Not What We Meant

11:30: Blue Room

- Test-driven theatre (photo)
- assumption that its about testing an individual class
- tests for tdd
  - steady, incremental design
  - constant positive reinforcement
  - i think before i code
  - things break when they're supposed to
  - surprising designs emerge
- write readable code
- interfaces, not internals
- protocols, not interfaces
- from simple to general
  - property-based testing is inverse? 
- "its about explaining the domain..."
- when you're lost, slow down
- test at the right level
- why does tdd work?
  - focussed 
    - able to separate logical from physical design 
    - one bite at a time: partitining complexity article
  - concrete
    - people can comprehend examples easier 
  - empirical
 


### Mark Aufflick / Xerxes Battiwalla - Bionic Implanted and Mobile Software in Six (years of) Easy (ish) Steps

13:20: Blue Room

- software stack
  - protocol defined in xml
  - parser generates code
- python and swift



### James Lewis - Betting On Performance: A Note on Hypothesis Driven Performance Testing

14:20: Green Room

- scientific publication platform; 15 years old c++; hard to change, eol
- apache bench
- siege
- vegeta


### Sara Chipps - Introducing kids to code through hardware using C++

15:40: Blue Room

- jewelbots


### Jeff Patton - How Agile Screwed Up Product Ownership, and 5 Things You Can Do to Fix It

16:45: Red Room

- stop treating the product owner like a customer
  - client vendor anti-pattern  
  - too many disciplines that a product owner needs to be across to be effective
  - instead, a core product team fulfils this: triad/trio/To3: ux/product designer, product manager, senior engineer
  - mindtheproduct.com: what exactly is a product manager article
  - teams own products, not people
- stop focusing on delivering software faster
  - delivering valuable featuers for customers is whats more important
  - output, (outcome, impact) different forms of value
  - velocity <> value
- don't assume you're building something worthwhile
  - always too many ideas
  - most ideas suck
  - but not ours! bias
  - define bets as hypothesis "we bet that ..."
    - discovery items, risky things
    - build, measure, learn
    - think, check, make
- stop spending so much time in the office
  - get out of office to invterview customers, observe them in their workplace
- stop hiding work from the team
  - empathy for customer, epiphanies it sparks
  - discovery work is team work

- how do we know what features are needed?