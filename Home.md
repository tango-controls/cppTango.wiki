# Clean code guidelines:

* standard naming patterns (for-loop): `for(size_t i = 0, size = ...; i < size; ++i)`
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

## 5 minutes inspiring video
[![5 minutes inspiring video](http://img.youtube.com/vi/zUVQhcu32rg/0.jpg)](https://www.youtube.com/watch?v=zUVQhcu32rg)