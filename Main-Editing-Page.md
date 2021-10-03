### Overview

This page will provide instructions on what specific blocks of code will be added to a framework script.

### Help

In order to provide some instruction to users of the Inventory, most pages have an associated help page that is toggled by clicking on the Help link in the two title bars. At the top of the framework script is a block of code that adds the user to the help table and sets the display option to show the help upon the first time the user enters this page.

#### Help Block

This block goes at the top of the framework script in the initial php block.

```php
# if help has not been seen yet,
  if (show_Help($db, $Sitepath . "/" . $package)) {
    $display = "display: block";
  } else {
    $display = "display: none";
  }
```

#### Main Help Section

The Main header and help page are positioned in the 'main' block which is after the topmenu sections. The Main Help provides background and definitions for the item being edited. The Listing Help page provides information on creating and editing items for this page.

For example, the IP Address Main Help explains what an IP Address is and how it's used in the system where the IP Address Listing Help provides information on how to add a new IP, edit an existing one, and other details about he listing itself such as the number of members which would prevent the IP Address from being Removed.

##### Main Header

Note the Division ID, **state**, can be omitted or use the name of the script. As long as the actual Division ID in the Main Help has the same name.

```html
<table class="ui-styled-table">
<tr>
  <th class="ui-state-default">State Editor</th>
  <th class="ui-state-default" width="20"><a href="javascript:;" onmousedown="toggleDiv('state-help');">Help</a></th>
</tr>
</table>
```

##### Main Help

The **display** variable here is created from the top help code block. Initially it's open for viewing but subsequent views the help page is hidden by default.

```html
<div id="state-help" style="<?php print $display; ?>">

<div class="main-help ui-widget-content">

<p>Enter Help Here</p>

</div>

</div>
```

#### Listing Help Section

The Listing Help page show the help for the list of data. It also provides additional information on the listing such as why a column has been displayed.

##### Listing Header

Much like the Main Header, this provides the toggle to open and close the Listing Help. Again, by default the Listing Help is open upon first visit to the page and subsequent views hides the Listing Help.

```html
<table class="ui-styled-table">
<tr>
  <th class="ui-state-default">State Listing</th>
  <th class="ui-state-default" width="20"><a href="javascript:;" onmousedown="toggleDiv('state-listing-help');">Help</a></th>
</tr>
</table>
```

##### Listing Help

Listing Help has a header line that is bolded followed by a brief description, how to edit, how to add, and at times, a note on any extra information about the listing.

```html
<div id="state-listing-help" style="<?php print $display; ?>">

<div class="main-help ui-widget-content">

<p><strong>Header</strong></p>

<p>Brief Description.</p>

<p>To edit a State, click on the entry in the listing. A dialog box will be displayed where you
can edit the current entry, or if there's some change you wish to make, you can add a new
State.</p>

<p>To add a new State, click the Add State button. A dialog box will be displayed where you can
add the necessary information and then save the new State.</p>

<p>Note: Notes</p>

</div>

</div>
```

### Javascript Functions

There are four common Javascript functions that are used in Editor scripts. There may be others depending on the function but these are the common ones you're most likely to encounter.

#### Delete Function

The Delete Function is called from the list of data by clicking the Remove button. When clicked, it passes the URL that needs to be called which is the edit name then **del.php**. For example, **state.del.php**. The URL also passes the ID of the data to be deleted.

The function itself is wrapped so that only an Administrator can delete items from the listing. There is a confirmation check and then if positive, the item is deleted.

```php
<?php
  if (check_userlevel($db, $AL_Admin)) {
?>
```

```javascript
function delete_line( p_script_url ) {
  var answer = confirm("Delete this State?")

  if (answer) {
    script = document.createElement('script');
    script.src = p_script_url;
    document.getElementsByTagName('head')[0].appendChild(script);
  }
}
```

```php
<?php
  }
?>
```

#### Attach File Function

The Attach File Function reads the Add item dialog box form, processes any data, and passes it to the mysql page. This page is typically called edit name and then **mysql.php**. For example, **state.mysql.php**.

There are two internal functions to clean the data which are defined in functions/jquery.inventory.js.

1. For string data, use the encode_URL(form id) to clean the data.
2. For radio button data, use the radio_Loop(form id, number of elements). This returns the value of the button that was checked.

When all data has been processed, it is passed to the mysql script to be processed.

```javascript
function attach_file( p_script_url, update ) {
  var af_form = document.createDialog;
  var af_url;

  af_url  = '?update='   + update;

  af_url += "&st_acronym="    + encode_URI(af_form.st_acronym.value);
  af_url += "&st_state="      + encode_URI(af_form.st_state.value);
  af_url += "&st_country="    + af_form.st_country.value;

  script = document.createElement('script');
  script.src = p_script_url + af_url;
  document.getElementsByTagName('head')[0].appendChild(script);
}
```

#### Update File Function

The Update File Function is very similar to the Attach File Function. The dialog box is filled from the selected item so there is an additional form id that is passed. Otherwise follow the description for the Attach File Function.

```javascript
function update_file( p_script_url, update ) {
  var uf_form = document.updateDialog;
  var uf_url;

  uf_url  = '?update='   + update;
  uf_url += '&id='       + uf_form.id.value;

  uf_url += "&st_acronym="    + encode_URI(uf_form.st_acronym.value);
  uf_url += "&st_state="      + encode_URI(uf_form.st_state.value);
  uf_url += "&st_country="    + uf_form.st_country.value;

  script = document.createElement('script');
  script.src = p_script_url + uf_url;
  document.getElementsByTagName('head')[0].appendChild(script);
}
```

#### Clear Fields Function

The Clear Fields Function basically redisplays the listing. Generally a -1 value is passed which can be ignored by the mysql script but at times might have a task that's only triggered when clear_fields() is called.

```javascript
function clear_fields() {
  show_file('state.mysql.php?update=-1');
}
```

### Dialog Boxes

The Dialog Box mechanism uses jQuery code to manage how it's used. This lets me standardize on how the dialog boxes are presented to users.

#### jQuery

jQuery is a Javascript extension so it's in the main HTML code and not PHP code. It is included in the head section of the php script as follows. (This includes the Inventory Javascript Functions.)

```javascript
<script type="text/javascript" language="javascript" src="<?php print $Siteroot; ?>/css/jquery.js"></script>
<script type="text/javascript" language="javascript" src="<?php print $Siteroot; ?>/css/themes/<?php print $_SESSION['theme']; ?>/jquery-ui.js"></script>
<link   rel="stylesheet" type="text/css"            href="<?php print $Siteroot; ?>/css/themes/<?php print $_SESSION['theme']; ?>/jquery-ui.css">
<script type="text/javascript" language="javascript" src="<?php print $Siteroot; ?>/functions/jquery.inventory.js"></script>
```

#### Dialog Box Sizing

Just so there's a quick sizing guide here.

Dialog Box Width is always 600 pixels wide.

Dialog Box Height starts at 150 pixels for one line and adds 25 pixels for each additional line.

#### jQuery Function

To activate jQuery, add the following two lines.

```javascript
$(document).ready( function() {
]);
```

#### Add Button

There are two items needed to create the **clickCreate** button that opens the **dialogCreate** dialog box.

First off is the jQuery code.

```javascript
  $( '#clickCreate' ).click(function() {
    $( "#dialogCreate" ).dialog('open');
  });
```

This is associated with the HTML to display the button. This block goes between the Main Help and Listing Help sections.

```html
<table class="ui-styled-table">
<tr>
  <td class="ui-widget-content button"><input type="button" id="clickCreate" value="Add Network"></td>
</tr>
</table>
```

#### dialogCreate Function

This is the function that manages the dialog box for creating an item. It provides the configuration and then the functions for clicking the **X**, the **Cancel**, and the **Add State** buttons. Notice that the **Cancel** and **Add State** functions call the **state.mysql.php** script. The **Add State** button uses the **attach_file()** function.

```javascript
  $( "#dialogCreate" ).dialog({
    autoOpen: false,
    modal: true,
    height: 200,
    width: 600,
    show: 'slide',
    hide: 'slide',
    closeOnEscape: true,
    dialogClass: 'dialogWithDropShadow',
    close: function(event, ui) {
      $( "#dialogCreate" ).hide();
    },
    buttons: [
      {
        text: "Cancel",
        click: function() {
          show_file('state.mysql.php?update=-1');
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Add State",
        click: function() {
          attach_file('state.mysql.php', 0);
          $( this ).dialog( "close" );
        }
      }
    ]
  });
```

#### dialogUpdate Function

This should basically look the same as the dialogCreate section with the additional **Update State** function.

```javascript
  $( "#dialogUpdate" ).dialog({
    autoOpen: false,
    modal: true,
    height: 200,
    width: 600,
    show: 'slide',
    hide: 'slide',
    closeOnEscape: true,
    dialogClass: 'dialogWithDropShadow',
    close: function(event, ui) {
      $( "#dialogUpdate" ).hide();
    },
    buttons: [
      {
        text: "Cancel",
        click: function() {
          show_file('state.mysql.php?update=-1');
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Update State",
        click: function() {
          update_file('state.mysql.php', 1);
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Add State",
        click: function() {
          update_file('state.mysql.php', 0);
          $( this ).dialog( "close" );
        }
      }
    ]
  });
```

#### dialogCreate Dialog Box

The Dialog Boxes go at the end of the framework script ahead of the footer. It's a simple form that you fill in and save.

```html
<div id="dialogCreate" title="Add State">

<form name="createDialog">

<table class="ui-styled-table">
<tr>
  <td class="ui-widget-content">Text: <input type="text" name="name" size="18"></td>
</tr>
</table>

</form>

</div>
```

#### dialogUpdate Dialog Box

This follows the dialogCreate Dialog Box. It should look exactly the same as the dialogCreate Dialog Box with the addition of the hidden id which is populated by the **state.fill.php** script.

```html
<div id="dialogUpdate" title="Edit State">

<form name="updateDialog">
<input type="hidden" name="id" value="0">

<table class="ui-styled-table">
<tr>
  <td class="ui-widget-content">Text: <input type="text" name="name" size="18"></td>
</tr>
</table>

</form>

</div>
```
