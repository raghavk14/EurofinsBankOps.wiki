# Bank Operations


This is a simple console based application developed with .Net core 2.1 framework. No 3rd party libraries are used in this.

The application can be cloned\downloaded and compiled to run.

For detailed understanding of every part\feature of the application, requested to go through the unit tests.

## Assumptions made

Since it was suggested to not use any 3rd party libraries, I haven't used any DB, Caching related packages for maintaining the application state. So used singleton pattern solely for this purpose.

The application follows the 'Producer\Consumer' model, hence it is required to ensure synchronisation. To keep the things simple I have made least use of locks or synchronisation constructs.

## Basic features
* Application allows the bank to dynamically set (scale up\scale down) the number of counters.
* The tokens are generated for various type of operations, such as deposit, withdraw, others in the 
  chronological order. Ex. D1,D2,W1,W2,W3,O1,O2 etc...
* The application provides the display of dashboard of counters and their tokens.
* The application automatically updates this dashboard as and when the tokens in the counters are processed.
* The counters entertain only one token at a time through their dedicated queues.
* The bank will not let the tokens of monetory transactions processed in non-monetory counters and vice versa.
* Token numbers will be reset at 12:00 AM everyday

## Design standards followed
### Patterns:
* Factory method - For generating various types of tokens
* Singleton - Vending machine, maintains the token list.
* Strategy - ITokenDistributor - It have various implementations (Uniform token distribution, Priority based 
             token distribution of tokens to counters). Bank will perform this distribution based on the type of 
             distributor injected at runtime.

### Principles
* Single Responsibility - Vending machine, Counters, Tokens
* Open-Closed - Counter, Token
* Interface Segregation - IBank, ITokenDistributor
* Dependency Inversion - Bank is injected with ITokenDistributor type at the runtime through its constructor

### Coding standards  
* Code structuring - Code constructs are properly grouped under various packages\libraries, namesapces, classes. 

* Naming - Camel cased naming is followed. Names are kept simple, relevant and readable. 
* Commenting standards - Inbuilt VS IDE code commenting features used for classes, methods, interfaces etc..
* Unit testing - Exhaustive list of unit tests are written. TDD is followed. 