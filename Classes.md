## User

Class containing all methods needed for user interactions with the site.

#### Constructor

Constructor as seen below takes three variables, a timestamp,userId and a username. These are gotten for the Users session upon login.

```
public function __construct($ts, $un, $uId){
    $this->timestamp = $ts;
    $this->userName = $un;
    $this->userId = $uId;
  }
```
#### 

## Time Methods

Here can be found the various methods used in order to deal with hours, minutes, seconds, time.

Including displaying times, hours and minute counts and minutes. Also including operations on time such as summing two hours:minute counts, adding times and finding duration between two times.

## Searching(Not yet Implemented)

Class containing methods for searching/traversing different data structures.

## Sorting(Not yet Implemented)

Class containing methods for sorting different data structures.



