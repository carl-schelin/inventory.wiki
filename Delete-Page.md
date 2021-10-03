### Overview

This article provides information on deleting an item from the inventory.

### Process

There's not much to say here. The id of the data is passed to the script, the script makes sure an admin is performing the function (this prevents someone from bypassing the delete function in the main script). Finally the page is refreshed.

```php
      $q_string  = "delete ";
      $q_string .= "from states ";
      $q_string .= "where st_id = " . $formVars['id'];
      $insert = mysqli_query($db, $q_string) or die($q_string . ": " . mysqli_error($db));

      print "clear_fields();\n";
```