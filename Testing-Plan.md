## Testing plan
To ensure the quality of the system, we use [[security coding standards|Secure-Coding-Standards-and-Checking-Compliance]], introduce various [[quality gates|Quality-Gates]], use multiple [[testing tools|Testing-Tools]] and [[static analysis tools|Static Analysis]].


### Security Coding Standards
As security is of paramount importance in this project, we define the secure coding standards the implementations should follow.
 - Server side
   - SEI CERT Oracle Coding Standard for Java
 - Native component
   - SEI CERT C Coding Standard
 - Client side
   - Android Secure Coding Standard
   
Compliance is checked automatically by SonarCloud and the IDE used during development.

_For details see: [[Security Coding Standards|Secure-Coding-Standards-and-Checking-Compliance]]_
 
 
### Quality Gates
As security is of utmost importance, we defined various quality gates for the implementation phase as well as the testing phase, which applies to all components of the system.

_For details see: [[Quality Gates|Quality-Gates]]_

To enforce code quality and security rules defined in Quality Gates, we plan to use the functionality provided by GitHub.

_For details see: [[Enforcing Code Quality and Security|Enforcing-Code-Quality-and-Security]]_


### Testing Tools
Apart from adhering to security guidelines and pre-defined processes, we also use several testing tools, such are:
 - Server side
   - The functional and basic security tests should be developed as end-to-end tests
   - sqlmap
 - Native component
   - Fuzzing: AFL
   - Valgrind
   - CPAChecker
 - Client side
   - Drozer
 
_For details see: [[Testing Tools|Testing-Tools]]_
 
### Static Analysis Tools
By using static analysis we plan to eliminate most of the vulnerabilities in our code as they arise. We plan to use tools that integrate with our development environment and support the technologies we use.
 - SpotBugs
 - SonarCloud
 
_For detail see: [[Static Analysis Tools|Static Analysis]]_