### Overview

This article provides information on how to fill in the form used to edit an item.

### return_Index Function

This function takes the variable that was retrieved from the table and the basic search string, and returns the index or what position it would be in for the drop down menu on the form.

### Process

The script accepts the passed id value of the item and then retrieves all the necessary information to fill in the form for editing.

Strings are using the internal function, mysqli_real_escape_string() to properly massage the string.

Otherwise radio buttons and selection indices use the **selected** option to set the proper listing.

The main thing to note is the updateDialog form is what's filled in.

```php
      $q_string  = "select st_state,st_acronym,st_country ";
      $q_string .= "from states ";
      $q_string .= "where st_id = " . $formVars['id'];
      $q_states = mysqli_query($db, $q_string) or die (mysqli_error($db));
      $a_states = mysqli_fetch_array($q_states);
      mysqli_free_result($q_states);

      $country = return_Index($db, $a_states['st_country'], "select cn_id from country order by cn_country");

      print "document.updateDialog.st_acronym.value = '"  . mysqli_real_escape_string($db, $a_states['st_acronym'])   . "';\n";
      print "document.updateDialog.st_state.value = '"    . mysqli_real_escape_string($db, $a_states['st_state'])    . "';\n";

      if ($country > 0) {
        print "document.updateDialog.st_country['" . $country . "'].selected = true;\n";
      }

      print "document.updateDialog.id.value = " . $formVars['id'] . ";\n";
```
