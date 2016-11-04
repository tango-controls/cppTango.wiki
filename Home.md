# Clean code guidelines:

* standard naming patterns (for-loop); 
* Avoid: 
  - nested ifs, 
  - huge switches, 
  - incomplete variable names; 
* each method does exactly one thing; 
* extract general purpose classes; 
* execution pattern: create than execute; 
* each class in its own header+source (export as few as needed by the user)
* Eliminate dead code 
 - always true/false; 
 - fixed value params 
 - Etc
* Use integral types to calculate time