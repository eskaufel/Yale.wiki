Yale has
* An easy to use recalculation logic
* Lazy recalculation
* Refreshed and removed a large part of the source code
* More tests

Yale is missing
* Owner objects in expressions (will probably be called context objects in Yale)
* Modify expressions
* Instance functions
* On demand variables

Yale will never have
* Support for different decimal separators, use `.` 
* Support for different functional argument separators, use `;`
* Support for different cultures. Invariant culture is used.
* External expression objects.

Variables are renamed to Values, and CalculationEngine is almost the same as a ComputeInstance.