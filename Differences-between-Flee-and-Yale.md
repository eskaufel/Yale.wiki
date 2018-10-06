In use the libraries are very similar, but there are some changes. 

Yale has
* An easy to use recalculation logic
* Lazy recalculation
* Refreshed and removed a large part of the source code
* Active development
* More tests

Yale road map
* Owner objects in expressions (will probably be called context objects in Yale)
* Modify expressions
* Instance functions
* On demand variables

Distant future
* Concurrent compute instance

Yale will never have
* Support for different decimal separators, use `.` 
* Support for different functional argument separators, use `;`
* Support for different cultures. Invariant culture is used
* External expression objects
* Access to restricted members

Most prominent API changes
* Variables are renamed to Values
* CalculationEngine is almost the same as a ComputeInstance
* Expression objects are internal only
