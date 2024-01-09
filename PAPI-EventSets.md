* [Event Sets](#markdown-header-event-sets)
	* [Creating an Event Set](#markdown-header-creating-an-event-set)
	* [Adding Events to an Event Set](#markdown-header-adding-events-to-an-event-set)
	* [Starting, Reading, Adding to, And Stopping an Event Set](#markdown-header-starting-reading-adding-to-and-stopping-an-event-set)
	* [Resetting Events in an Event Set](#markdown-header-resetting-events-in-an-event-set)
	* [Removing Events in an Event Set](#markdown-header-removing-events-in-an-event-set)
	* [Emptying and Destroying an Event Set](#markdown-header-emptying-and-destroying-an-event-set)
	* [The State of an Event Set](#markdown-header-the-state-of-an-event-set)

***
# Event Sets
Event Sets are user-defined groups of hardware events (preset or native), which are used in conjunction with one another to provide meaningful information. The user specifies the events to be added to an Event Set, and other attributes, such as: the counting domain (user or kernel), whether or not the events in the Event Set are to be multiplexed, and whether the Event Set is to be used for overflow or profiling. Other settings for the Event Set are maintained by PAPI, such as: what low-level hardware registers to use, the most recently read counter values, and the state of the Event Set (running/not running). Event Sets provide an effective abstraction for the organization of information associated with counting hardware events. The PAPI library manages the memory for Event Sets with a user interface through integer handles to simplify calling conventions. The user is free to allocate and use any number of them provided the substrate can provide the required resources. Only one Event Set can be in active use at any time in a given thread or process.


## Creating an Event Set
An event set can be created by calling the following low-level function:

### C:
 
	PAPI_create_eventset(*EventSet)


### Fortran:

	PAPIF_create_eventset(EventSet, check)

 

### Arguments

* *EventSet* -- Address of an integer location to store the new EventSet handle.

Once it has been created, the user may add hardware events to the EventSet by calling PAPI\_add\_event or PAPI\_add\_events.

On success, this function returns PAPI\_OK. On error, a non-zero error code is returned.

For a code example using this function, see the next section.


## Adding Events to an Event Set

Hardware events can be added to an event set by calling the following low-level functions:

### C:

 
	PAPI_add_event(EventSet, EventCode)
	PAPI_add_events(EventSet, *EventCode, number)

 
### Fortran:

 
	PAPIF_add_event(EventSet, EventCode, check)
	PAPIF_add_events(EventSet, EventCode, number, check)

 
### Arguments
 
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI\_TOT\_INS. 
* **EventCode* -- address of an array of defined events. 
* *number* -- an integer indicating the number of events in the array **EventCode*.

 
**PAPI\_add\_event** adds a single hardware event to a PAPI event set.

**PAPI\_add\_events** does the same as PAPI_add_event, but for an array of hardware event codes.

In the following code example, the preset event, PAPI\_TOT\_INS is added to an event set:

 
	#include <papi.h>
	#include <stdio.h>
	#include <stdlib.h>

	/* If error: undefined reference to `handle_error`
	occurs, please see PAPI Overview, specifically the 
	section titled Example Code. 
	https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview#example-code */
	void handle_error(int retval);
	
	int main()
	{
	int EventSet = PAPI_NULL;
	int retval;
	
	/* Initialize the PAPI library */
	retval = PAPI_library_init(PAPI_VER_CURRENT);
	
	if (retval != PAPI_VER_CURRENT) {
	  fprintf(stderr, "PAPI library init error!\n");
	  exit(1); 
	}
	
	/* Create an EventSet */ 
	if (PAPI_create_eventset(&EventSet) != PAPI_OK)
	  handle_error(1);
	
	/* Add Total Instructions Executed to our EventSet */
	if (PAPI_add_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	  handle_error(1);
	}
 

On success, both of these functions return PAPI\_OK and on error, a non-zero error code is returned.


## Starting, Reading, Adding to, and Stopping an Event Set

Hardware events in an event set can be started, read, added, and stopped by calling the following low-level functions, respectively:

### C:

 
	PAPI_start(EventSet)
	PAPI_read(EventSet, *values)
	PAPI_accum(EventSet, *values)
	PAPI_stop(EventSet, *values)

 
### Fortran:

 
	PAPIF_start(EventSet, check)
	PAPIF_read(EventSet, values, check)
	PAPIF_accum(EventSet, values, check)
	PAPIF_stop(EventSet, values, check)

 

### Arguments
 
* *EventSet* -- an integer handle for a PAPI Event Set as created by PAPI\_create\_eventset.
* **values* -- an array to hold the counter values of the counting events.

 
**PAPI\_start** starts the counting events in a previously defined event set.

**PAPI\_read** reads (copies) the counters of the indicated event set into the array, values. The counters are left counting after the read without resetting.

**PAPI\_accum** adds the counters of the indicated event set into the array, values. The counters are reset and left counting after the call of this function.

**PAPI\_stop** stops the counting events in a previously defined event set and returns the current events.

The following is a code example of using PAPI\_start to start the counting of events in an event set, PAPI\_read to read the counters of the same event set into the array values, and PAPI\_stop to stop the counting of events in the event set:

 
	#include <papi.h>
	#include <stdio.h>
	#include <stdlib.h>

	/* If error: undefined reference to `handle_error`
	occurs, please see PAPI Overview, specifically the 
	section titled Example Code. 
	https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview#example-code */
	void handle_error(int retval);
	    
	int main()
	{
	int retval, EventSet = PAPI_NULL;
	long_long values[1];
	
	/* Initialize the PAPI library */
	retval = PAPI_library_init(PAPI_VER_CURRENT);
	
	if (retval != PAPI_VER_CURRENT) {
	  fprintf(stderr, "PAPI library init error!\n");
	  exit(1);
	}
	
	/* Create the Event Set */
	if (PAPI_create_eventset(&EventSet) != PAPI_OK)
	    handle_error(1);
	
	/* Add Total Instructions Executed to our EventSet */
	if (PAPI_add_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	    handle_error(1);
	
	/* Start counting */
	if (PAPI_start(EventSet) != PAPI_OK)
	    handle_error(1);
	
	/* Do some computation here */
	
	if (PAPI_read(EventSet, values) != PAPI_OK)
	    handle_error(1);
	
	/* Do some computation here */
	
	if (PAPI_stop(EventSet, values) != PAPI_OK)
	    handle_error(1);
	}
 

On success, these functions return PAPI\_OK and on error, a non-zero error code is returned.

## Resetting Events in an Event Set

The hardware event counts in an event set can be reset to zero by calling the following low-level function:

### C:

 
	PAPI_reset(EventSet)

 
### Fortran:

 
	PAPIF_reset(EventSet, check)

 
### Arguments
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.

For example, the EventSet in the code example of the previous section could have been reset to zero by adding the following lines:

 
	if (PAPI_reset(EventSet) != PAPI_OK)
	  handle_error(1);

 
On success, this function returns PAPI\_OK and on error, a non-zero error code is returned.


## Removing Events in an Event Set
A hardware event and an array of hardware events can be removed from an event set by calling the following low-level functions, respectively:

## C:

 
	PAPI_remove_event(EventSet, EventCode)
	PAPI_remove_events(EventSet, EventCode, number)

 
## Fortran:

 
	PAPIF_remove_event(EventSet, EventCode, check)
	PAPIF_remove_events(EventSet, EventCode, number, check)

 
### Arguments
 
* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.
* *EventCode* -- a defined event such as PAPI_TOT_INS or a native event. 
* **EventCode* -- an array of defined events.
* *number* -- an integer indicating the number of events in the array *EventCode.

 
**PAPI\_remove\_event** removes a single hardware event from a PAPI event set.

**PAPI\_remove\_events**, does the same as PAPI_remove_event, but for an array of hardware event codes.

In the following code example, PAPI\_remove\_event is used to remove the event, PAPI\_TOT\_INS, from an event set:

 
	#include <papi.h>
	#include <stdio.h>
	#include <stdlib.h>

	/* If error: undefined reference to `handle_error`
	occurs, please see PAPI Overview, specifically the 
	section titled Example Code. 
	https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview#example-code */
	void handle_error(int retval);

	int main()
	{
	int retval, EventSet = PAPI_NULL;
	
	/* Initialize the PAPI library */
	retval = PAPI_library_init(PAPI_VER_CURRENT);
	
	if (retval != PAPI_VER_CURRENT) {
	  fprintf(stderr, "PAPI library init error!\n");
	  exit(1);
	}
	
	/* Create an EventSet */ 
	if (PAPI_create_eventset(&EventSet) != PAPI_OK)
	  handle_error(1);
	
	/* Add Total Instructions Executed to our EventSet */
	if (PAPI_add_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	  handle_error(1);
	
	/* Remove event */
	if (PAPI_remove_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	  handle_error(1);
	}
 

On success, these functions return PAPI\_OK and on error, a non-zero error code is returned.


## Emptying and Destroying an Event Set
All the events in an event set can be emptied and destroyed by calling the following low-level functions, respectively:

### C:

 
	PAPI_cleanup_eventset(EventSet)
	PAPI_destroy_eventset(EventSet)

 
### Fortran:

 
	PAPIF_cleanup_eventset(EventSet, check)
	PAPIF_destroy_eventset(EventSet, check)
 

### Arguments

* *EventSet* -- an integer handle for a PAPI event set as created by PAPI\_create\_eventset.

Note that the event set must be empty in order to use PAPI\_destroy\_eventset.

In the following code example, PAPI\_cleanup\_eventset is used to empty all the events from an event set and PAPI\_destroy\_eventset is used to deallocate the memory associated with the empty event set:

 
	#include <papi.h>
	#include <stdio.h>
	#include <stdlib.h>

	/* If error: undefined reference to `handle_error`
	occurs, please see PAPI Overview, specifically the 
	section titled Example Code. 
	https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview#example-code */
	void handle_error(int retval);
	   
	int main()
	{
	int retval, EventSet = PAPI_NULL;
	
	/* Initialize the PAPI library */
	retval = PAPI_library_init(PAPI_VER_CURRENT);
	
	if (retval != PAPI_VER_CURRENT) {
	  fprintf(stderr, "PAPI library init error!\n");
	  exit(1);
	}
	
	/* Create the EventSet */ 
	if (PAPI_create_eventset(&EventSet) != PAPI_OK)
	    handle_error(1);
	
	/* Add Total Instructions Executed to our EventSet */
	if (PAPI_add_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	    handle_error(1);
	
	/* Remove all events in the eventset */
	if (PAPI_cleanup_eventset(EventSet) != PAPI_OK)
	  handle_error(1);
	
	/* Free all memory and data structures, EventSet must be empty. */
	if (PAPI_destroy_eventset(&EventSet) != PAPI_OK)
	  handle_error(1);
	}
 

On success, these functions return PAPI\_OK and on error, a non-zero error code is returned.


## The State of an Event Set
The counting state of an Event Set can be obtained by calling the following low-level function:

### C:

 
	PAPI_state(EventSet, *status)
	
 
### Fortran:

 
	PAPIF_state(EventSet, status, check)

 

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

In the following code example, PAPI\_state is used to return the counting state of an EventSet:

 
	#include <papi.h>
	#include <stdio.h>
	#include <stdlib.h>

	/* If error: undefined reference to `handle_error`
	occurs, please see PAPI Overview, specifically the 
	section titled Example Code. 
	https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview#example-code */
	void handle_error(int retval);
	
	int main ()
	{
	int retval, status = 0, EventSet = PAPI_NULL;
	
	/* Initialize the PAPI library */
	retval = PAPI_library_init(PAPI_VER_CURRENT);
	
	if (retval != PAPI_VER_CURRENT) {
	  fprintf(stderr, "PAPI library init error!\n");
	  exit(1);
	}
	
	/* Create the EventSet */
	if (PAPI_create_eventset(&EventSet) != PAPI_OK)
	  handle_error(1);
	
	/* Add Total Instructions Executed to our EventSet */
	if (PAPI_add_event(EventSet, PAPI_TOT_INS) != PAPI_OK)
	  handle_error(1);
	
	/* Start counting */
	if (PAPI_state(EventSet, &status) != PAPI_OK)
	  handle_error(1);
	
	printf("State is now %d\n", status);
	
	if (PAPI_start(EventSet) != PAPI_OK)
	  handle_error(1);
	
	if (PAPI_state(EventSet, &status) != PAPI_OK)
	  handle_error(1);
	
	printf("State is now %d\n", status);
	}
 


### Output 

	State is now 1
	State is now 2
 

On success, this function returns PAPI\_OK and on error, a non-zero error code is returned.