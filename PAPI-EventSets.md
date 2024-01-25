* [Event Sets](#event-sets)
	* [Creating an Event Set](#creating-an-event-set)
	* [Adding Events to an Event Set](#adding-events-to-an-event-set)
	* [Starting, Reading, Adding to, and Stopping an Event Set](#starting-reading-adding-to-and-stopping-an-event-set)
	* [Resetting Events in an Event Set](#resetting-events-in-an-event-set)
	* [Removing Events in an Event Set](#removing-events-in-an-event-set)
	* [Emptying and Destroying an Event Set](#emptying-and-destroying-an-event-set)
	* [The State of an Event Set](#the-state-of-an-event-set)

***
# Event Sets
Event Sets are user-defined groups of hardware events (preset or native), which are used in conjunction with one another to provide meaningful information. The user specifies the events to be added to an Event Set, and other attributes, such as: the counting domain (user or kernel), whether or not the events in the Event Set are to be multiplexed, and whether the Event Set is to be used for overflow or profiling. Other settings for the Event Set are maintained by PAPI, such as: what low-level hardware registers to use, the most recently read counter values, and the state of the Event Set (running/not running). Event Sets provide an effective abstraction for the organization of information associated with counting hardware events. The PAPI library manages the memory for Event Sets with a user interface through integer handles to simplify calling conventions. The user is free to allocate and use any number of them provided the substrate can provide the required resources. Only one Event Set can be in active use at any time in a given thread or process.


## Creating an Event Set
An event set can be created by calling the following low-level function:

### C:
```c  
int EventSet = PAPI_NULL;
int retval = PAPI_create_eventset(&EventSet);
```
Arguments for `PAPI_create_eventset`:

* *EventSet* -- address of an integer location to store the new EventSet handle.

### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, check
EventSet = PAPI_NULL
call PAPIF_create_eventset(EventSet, check)
```
Fortran arguments for `PAPIF_create_eventset`:
* *EventSet* -- address of an integer location to store the new EventSet handle.
* *check* -- an error return value for Fortran.
 
<!---
### Arguments

* **EventSet* -- Address of an integer location to store the new EventSet handle.
--->

Once it has been created, the user may add hardware events to the EventSet by calling PAPI\_add\_event or PAPI\_add\_events.

On success, this function returns PAPI\_OK. On error, a non-zero error code is returned.

For a code example using this function, see the next section.


## Adding Events to an Event Set

Hardware events can be added to an event set by calling the following low-level functions:

### C:
```c
int EventSet, EventCode;
int retval = PAPI_add_event(EventSet, EventCode);
```
Arguments for `PAPI_add_event`:

* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI\_TOT\_INS. 
```c
int EventSet, EventCode, number;
int retval = PAPI_add_events(EventSet, EventCode, number);
```
Arguments for `PAPI_add_events`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- array of defined events.
* *number* -- an integer indicating the number of events in the array **EventCode*.
 
### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, EventCode, check
call PAPIF_add_event(EventSet, EventCode, check)
```
Fortran arguments for `PAPIF_add_event`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI\_TOT\_INS. 
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, number, check
call PAPIF_add_events(EventSet, EventCode, number, check)
```
Fortran arguments for `PAPIF_add_events`:

* *EventSet* --  an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- an array of defined events.
* *number* -- an integer indicating the number of events in the array **EventCode*.
* *check* -- an error return value for Fortran.


<!---
### Arguments
 
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI\_TOT\_INS. 
* **EventCode* -- address of an array of defined events. 
* *number* -- an integer indicating the number of events in the array **EventCode*.
--->
 
**PAPI\_add\_event** adds a single hardware event to a PAPI event set.

**PAPI\_add\_events** does the same as PAPI_add_event, but for an array of hardware event codes.

In the following code example, the preset event, PAPI\_TOT\_INS is added to an event set:

```c
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}
	
int main()
{
    int EventSet = PAPI_NULL;
    int retval;
	
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT)
        handle_error(retval);
	
    /* Create an EventSet */
    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Add Total Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32mPASSED\n\033[0m");
    exit(0); 
}
```
### Output
    PASSED

On success, both of these PAPI functions return PAPI\_OK and the above output is returned. On error, a non-zero error code is returned.


## Starting, Reading, Adding to, and Stopping an Event Set

Hardware events in an event set can be started, read, added, and stopped by calling the following low-level functions, respectively:

### C:
```c
int EventSet;
int retval = PAPI_start(EventSet);
```
Arguments for `PAPI_start`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.

```c
int EventSet;
long long values[]; // must declare size of array
int retval = PAPI_read(EventSet, values);
```
Arguments for `PAPI_read`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- an array to hold the counter values of the counting events.

```c
int EventSet;
long long values[]; // must declare size of array
int retval = PAPI_accum(EventSet, values);
```
Arguments for `PAPI_accum`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- an array to hold the counter values of the counting events.

```c
int EventSet;
long long values[]; // must declare size of array
int retval = PAPI_stop(EventSet, values);
```
Arguments for `PAPI_stop`:
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- an array to hold the counter values of the counting events.

### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, check
call PAPIF_start(EventSet, check)
```
Fortran arguments for `PAPIF_start`:

* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, check
integer(c_long_long) values,
PAPIF_read(EventSet, values, check)
```
Fortran arguments for `PAPIF_read`:

* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- hold the counter values of the counting events.
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, check
integer(c_long_long) values
PAPIF_accum(EventSet, values, check)
```
Fortran arguments for `PAPIF_accum`:

* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- hold the counter values of the counting events.
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, check
integer(c_long_long) values
PAPIF_stop(EventSet, values, check)
```
Fortran arguments for `PAPIF_stop`:

* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *values* -- hold the counter values of the counting events.
* *check* -- an error return value for Fortran.


<!---
### Arguments
 
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* **values* -- an array to hold the counter values of the counting events.
--->
 
**PAPI\_start** starts the counting events in a previously defined event set.

**PAPI\_read** reads (copies) the counters of the indicated event set into the array, values. The counters are left counting after the read without resetting.

**PAPI\_accum** adds the counters of the indicated event set into the array, values. The counters are reset and left counting after the call of this function.

**PAPI\_stop** stops the counting events in a previously defined event set and returns the current events.

The following is a code example of using PAPI\_start to start the counting of events in an event set, PAPI\_read to read the counters of the same event set into the array values, and PAPI\_stop to stop the counting of events in the event set:

```c 
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}
	    
int main()
{
    int retval, EventSet = PAPI_NULL;
    long_long values[1];
	
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT)
        handle_error(retval);
	
    /* Create the Event Set */
    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Add Total Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Start counting */
    retval = PAPI_start(EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Do some computation here */

    retval = PAPI_read(EventSet, values);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Do some computation here */

    retval = PAPI_stop(EventSet, values);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32mPASSED\n\033[0m");
    exit(0); 
}
``` 
### Output
    PASSED

On success, all PAPI functions return PAPI\_OK and the above output is returned. On error, a non-zero error code is returned.

## Resetting Events in an Event Set

The hardware event counts in an event set can be reset to zero by calling the following low-level function:

### C:
```c
int EventSet;
int retval = PAPI_reset(EventSet);
```
Arguments for `PAPI_reset`:
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.

 
### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, check
call PAPIF_reset(EventSet, check)
```
Fortran arguments for `PAPIF_reset`:

* *EventSet* --  an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *check* -- an error return value for Fortran.

<!--- 
### Arguments
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
--->

For example, the EventSet in the code example of the previous section could have been reset to zero by adding the following lines:

	retval = PAPI_reset(EventSet);      
	if (retval != PAPI_OK)
	  handle_error(retval);

 
On success, this function returns PAPI\_OK and on error, a non-zero error code is returned.


## Removing Events in an Event Set
A hardware event and an array of hardware events can be removed from an event set by calling the following low-level functions, respectively:

## C:
```c
int EventSet, EventCode;
int retval = PAPI_remove_event(EventSet, EventCode);
```
Arguments for `PAPI_remove_event`:
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI_TOT_INS or a native event. 

```c
int EventSet, number;
int EventCode[]; // must declare size of array
int retval = PAPI_remove_events(EventSet, EventCode, number);
```
Arguments for `PAPI_remove_events`:
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *EventCode* -- an array of defined events.
* *number* -- an integer indicating the number of events in the array *EventCode.
 
## Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, EventCode, check
call PAPIF_remove_event(EventSet, EventCode, check)
```
Fortran arguments for `PAPIF_remove_event`:

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI_TOT_INS or a native event. 
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, number, check
call PAPIF_remove_events(EventSet, EventCode, number, check)
```
Fortran arguments for `PAPIF_remove_events`:

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *number* -- an integer indicating the number of events in the array *EventCode.
* *check* -- an error return value for Fortran.

<!--- 
### Arguments
 
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI_TOT_INS or a native event. 
* **EventCode* -- an array of defined events.
* *number* -- an integer indicating the number of events in the array *EventCode.
--->
 
**PAPI\_remove\_event** removes a single hardware event from a PAPI event set.

**PAPI\_remove\_events**, does the same as PAPI_remove_event, but for an array of hardware event codes.

In the following code example, PAPI\_remove\_event is used to remove the event, PAPI\_TOT\_INS, from an event set:

```c 
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}

int main()
{
    int retval, EventSet = PAPI_NULL;
	
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT)
        handle_error(retval);
	
    /* Create an EventSet */
    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Add Total Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Remove event */
    retval = PAPI_remove_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32mPASSED\n\033[0m");
    exit(0);    
}
```
### Output
    PASSED

On success, all PAPI functions return PAPI\_OK and the above output is returned. On error, a non-zero error code is returned.


## Emptying and Destroying an Event Set
All the events in an event set can be emptied and destroyed by calling the following low-level functions, respectively:

### C:
```c
int EventSet;
int retval = PAPI_cleanup_eventset(EventSet);
```
Arguments for `PAPI_cleanup_eventset`:

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI_create_eventset.

```c
int EventSet;
int retval = PAPI_destroy_eventset(&EventSet);
```
Arguments for `PAPI_destroy_eventset`:

* *EventSet* -- a pointer to the integer handle for a PAPI event set as created by PAPI_create_eventset. The value pointed to by EventSet is then set to PAPI_NULL on success. 

* ***
 
### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, check
call PAPIF_cleanup_eventset(EventSet, check)
```
Fortran arguments for `PAPIF_cleanup_eventset`:

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI_create_eventset.
* *check* -- an error return value for Fortran.

```fortran
use iso_c_binding
integer(c_int) EventSet, check
call PAPIF_destroy_eventset(EventSet, check)
```
 Fortran arguments for `PAPIF_destroy_eventset`:

* *EventSet* -- integer handle for a PAPI event set as created by PAPI_create_eventset. The value pointed to by EventSet is then set to PAPI_NULL on success. 
* *check* -- an error return value for Fortran.

<!---
### Arguments

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* **EventSet* -- a pointer to the integer handle for a PAPI event set as created by PAPI_create_eventset.
--->

Note that the event set must be empty in order to use PAPI\_destroy\_eventset.

In the following code example, PAPI\_cleanup\_eventset is used to empty all the events from an event set and PAPI\_destroy\_eventset is used to deallocate the memory associated with the empty event set:

```c 
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}
	   
int main()
{
    int retval, EventSet = PAPI_NULL;
	
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT)
        handle_error(retval);
	
    /* Create the EventSet */
    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Add Total Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Remove all events in the eventset */
    retval = PAPI_cleanup_eventset(EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Free all memory and data structures, EventSet must be empty. */
    retval = PAPI_destroy_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32mPASSED\n\033[0m");
    exit(0); 
}
```
### Output
    PASSED

On success, all PAPI functions return PAPI\_OK and the above output is returned. On error, a non-zero error code is returned.


## The State of an Event Set
The counting state of an Event Set can be obtained by calling the following low-level function:

### C:
```c
int EventSet, status;
int retval = PAPI_state(EventSet, &status);
```
Arguments for `PAPI_state`:
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI_create_eventset.
* *status* -- an integer containing a boolean combination of one or more of the nonzero constants as defined in the PAPI header file (papi.h). A non exhaustive list can be seen in the table below.
	
### Fortran:
```fortran
use iso_c_binding
integer(c_int) EventSet, status, check
call PAPIF_state(EventSet, status, check)
```
Fortran arguments for `PAPIF_state`:

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI_create_eventset.
* *status* -- an integer containing a boolean combination of one or more of the nonzero constants as defined in the PAPI header file (fpapi.h). A non exhaustive list can be seen in the table below.
* *check* -- an error return value for Fortran.

| Status| Description|
|---|---|
|PAPI\_STOPPED |EventSet is stopped	|
|PAPI\_RUNNING |EventSet is running	|
|PAPI\_PAUSED	 |EventSet temporarily disabled by the library |
|PAPI\_NOT\_INIT	|EventSet defined, but not initialized |
|PAPI\_OVERFLOWING |EventSet has overflow enabled |
|PAPI\_PROFILING	| EventSet has profiling enabled |
|PAPI\_MULTIPLEXING	| EventSet has multiplexing enabled |
|PAPI\_ATTACHED	| EventSet is attached to another thread/process |
|PAPI\_CPU\_ATTACHED	| EventSet is attached to a specific cpu |



<!---
### Arguments
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *status* -- an integer containing a Boolean combination of one or more of the following nonzero constants as defined in the PAPI header file, papi.h:

| Status| Description|
|---|---|
|PAPI\_STOPPED |EventSet is stopped	|
|PAPI\_RUNNING |EventSet is running	|
|PAPI\_PAUSED	 |EventSet temporarily disabled by the library |
|PAPI\_NOT\_INIT	|EventSet defined, but not initialized |
|PAPI\_OVERFLOWING |EventSet has overflow enabled |
|PAPI\_PROFILING	| EventSet has profiling enabled |
|PAPI\_MULTIPLEXING	| EventSet has multiplexing enabled |
|PAPI\_ATTACHED	| EventSet is attached to another thread/process |
|PAPI\_CPU\_ATTACHED	| EventSet is attached to a specific cpu |
--->

In the following code example, PAPI\_state is used to return the counting state of an EventSet:

```c
#include <papi.h>
#include <stdio.h>
#include <stdlib.h>

void handle_error (int retval)
{
    printf("PAPI error %d: %s\n", retval, PAPI_strerror(retval));
    exit(1);
}
	
int main ()
{
    int retval, status = 0, EventSet = PAPI_NULL;
	
    /* Initialize the PAPI library */
    retval = PAPI_library_init(PAPI_VER_CURRENT);
    if (retval != PAPI_VER_CURRENT)
        handle_error(retval);
	
    /* Create the EventSet */
    retval = PAPI_create_eventset(&EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Add Total Instructions Executed to our EventSet */
    retval = PAPI_add_event(EventSet, PAPI_TOT_INS);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    /* Start counting */
    retval = PAPI_state(EventSet, &status);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    printf("State is now %d\n", status);

    retval = PAPI_start(EventSet);
    if (retval != PAPI_OK)
        handle_error(retval);

    retval = PAPI_state(EventSet, &status);
    if (retval != PAPI_OK)
        handle_error(retval);
	
    printf("State is now %d\n", status);

    /* Executes if all low-level PAPI
    function calls returned PAPI_OK */
    printf("\033[0;32m\n\nPASSED\n\033[0m");
    exit(0); 
}
```


### Output 

	State is now 1
	State is now 2


	PASSED

 

On success, all PAPI functions return PAPI\_OK and the above output is returned. On error, a non-zero error code is returned.