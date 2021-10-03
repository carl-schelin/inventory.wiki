### Overview

This is the main code for saving or updating changes to the info and then displaying, mostly as a table, the data.

### Queries

All queries must pass errors to the error.php script. This is done with the following line. The error.php script presents a message to the user indicating an error and sends an email to the identified admin of the Inventory to advise them of the error.

```php
$q_state = mysqli_query($db, $q_string) or die(header("Location: " . $Siteroot . "/error.php?script=" . $package . "&error=" . $q_string . "&mysql=" . mysqli_error($db)));
```

### Save/Update Data

This should be fairly obvious. The clean function does a trim (so no leading or trailing spaces) and ensures the data doesn't exceed the expected length. This should match whatever the table column defines but of course can be smaller.

Following this are any items that must be defined, mainly numeric values. As they're not quoted, a numeric value must at minimum be zero (0). In addition, true and false checkboxes must be converted to a one (1) or zero (0) so there's a check and update.

As the passed value is identified as **update**, a passed value of zero (0) means this is an addition to the database and a passed value of one (1) means this is an update to existing data.

```php
      if ($formVars['update'] == 0 || $formVars['update'] == 1) {
        $formVars['id']               = clean($_GET['id'],              10);
        $formVars['st_acronym']       = clean($_GET['st_acronym'],      10);
        $formVars['st_state']         = clean($_GET['st_state'],       255);
        $formVars['st_default']       = clean($_GET['st_default'],      10);
        $formVars['st_country']       = clean($_GET['st_country'],      10);

        if ($formVars['id'] == '') {
          $formVars['id'] = 0;
        }
        if ($formVars['st_default'] == 'true') {
          $formVars['st_default'] = 1;
        } else {
          $formVars['st_default'] = 0;
        }

        if (strlen($formVars['st_state']) > 0) {
          logaccess($db, $_SESSION['uid'], $package, "Building the query.");

          $q_string =
            "st_acronym      = \"" . $formVars['st_acronym']     . "\"," .
            "st_state        = \"" . $formVars['st_state']       . "\"," .
            "st_default      =   " . $formVars['st_default']     . "," . 
            "st_country      =   " . $formVars['st_country'];

          if ($formVars['update'] == 0) {
            $q_string = "insert into states set st_id = NULL, " . $q_string;
          }
          if ($formVars['update'] == 1) {
            $q_string = "update states set " . $q_string . " where st_id = " . $formVars['id'];
          }

          logaccess($db, $_SESSION['uid'], $package, "Saving Changes to: " . $formVars['st_state']);

          mysqli_query($db, $q_string) or die($q_string . ": " . mysqli_error($db));
```

### Displaying Data

The delete column is wrapped to ensure only Administrators can make changes to the data. The data column must be 160 characters wide.

Always check that data was returned and display an error message if no data is available.

```php
      if (mysqli_num_rows($q_states) > 0) {
        while ($a_states = mysqli_fetch_array($q_states)) {
          # display found data
        }
      } else {
        $output .= "<tr>";
        $output .= "  <td class=\"ui-widget-content\" colspan=\"4\">No records found.</td>";
        $output .= "</tr>";
      }
```

There are two items that need to be in place.

The call to the fill script. Note that jQuery opens the window at the top of the listing which can be an issue if you're further down a page. The resolution to this is to use the **return false** option which opens the dialog box whereever you are on screen.

```php
          $linkstart = "<a href=\"#\" onclick=\"show_file('state.fill.php?id="  . $a_states['st_id'] . "');jQuery('#dialogUpdate').dialog('open');return false;\">";
```

And the call to the delete script.

```php
$linkdel   = "<input type=\"button\" value=\"Remove\" onclick=\"delete_line('state.del.php?id=" . $a_states['st_id'] . "');\">";
```

When done, send the information back to the framework script.

```php
      print "document.getElementById('table_mysql').innerHTML = '" . mysqli_real_escape_string($db, $output) . "';\n\n";
```
