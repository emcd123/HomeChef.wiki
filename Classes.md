# User

Class containing all methods needed for user interactions with the site.

### Constructor

Constructor as seen below takes three variables, a timestamp,userId and a username. These are gotten for the Users session upon login.

```
public function __construct(string time $ts, string $un, string $uId){
    $this->timestamp = $ts;
    $this->userName = $un;
    $this->userId = $uId;
  }
```

### kick_user()
Checks if user session contains a userId and if not kicks them back to login.

### check_new_user()

Checks if the user is a new user and if so prompts them to begin using the app by creating their first content entry.

# Recipe

### fetchRecipes()
Pulls in all of the users main content into an array.
```
No args,

Return Array 
```

### displayRecipesRecent( array (string key => string value) )

Displays subset of main content with particular criteria for selection

```
Returns a HTML Table
```

### add_recipe()

### update_recipe()

### delete_recipe()

# Time Methods

Here can be found the various methods used in order to deal with hours, minutes, seconds, time.

Including displaying times, hours and minute counts and minutes. Also including operations on time such as summing two hours:minute counts, adding times and finding duration between two times.

# Searching(Not yet Implemented)

Class containing methods for searching/traversing different data structures.

# Sorting(Not yet Implemented)

Class containing methods for sorting different data structures.



