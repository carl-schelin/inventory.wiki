===Overview===

This article provides the common information needed to add dialog boxes to the editors.

===jQuery Code===

The Inventory uses some jQuery code to manage the user interface. In order to provide a common set of dialog boxes to users, follow the dialog box sizing guidelines and create a New dialog box and an Update dialog box.

====Dialog Box Sizing====

Dialog Box Width is always 600 pixels.

Dialog Box Heights are different depending upon the number of lines. It starts with one line at 150 pixels and you simply add 25 pixels for each additional line of the dialog box.

====jQuery====

In the head section of the editor framework, add the following.

<pre>$(document).ready( function() {
]);</pre>

=====Add Dialog Box=====

You'll need to add the Add Button code.

<pre>  $( '#clickCreate' ).click(function() {
    $( "#dialogCreate" ).dialog('open');
  });</pre>

Then the HTML needs to be added. The id field matches what you called it in the jQuery code.

<pre><table class="ui-styled-table">
<tr>
  <td class="ui-widget-content button"><input type="button" id="clickCreate" value="Add Network"></td>
</tr>
</table></pre>

For the Create Dialog description, add the following code. For most editor frameworks, you have just the two dialog boxes. A Create and an Update one. In some places, you may have more than one. Just be descriptive and consistent.

Make sure you change the description of the buttons and the called mysql script.

<pre>  $( "#dialogCreate" ).dialog({
    autoOpen: false,
    modal: true,
    height: 200,
    width: 1100,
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
          show_file('maintenance.windows.mysql.php?update=-1');
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Add Maintenance Window",
        click: function() {
          attach_file('maintenance.windows.mysql.php', 0);
          $( this ).dialog( "close" );
        }
      }
    ]
  });</pre>

=====Update Dialog Box=====

For the updates, the main entry in the listing is a clickable link that brings up the dialog box used to update the selected entry. This is a second dialog box with the only change being the addition of the code for Updating the data. In addition, an Add data button is available in case you want to make a small change to duplicate an entry.

In the mysql script in the code that lists the entries is the follow code. It calls the necessary fill script that retrieves data from the database and fills in the update dialog box.

Note the return value. For jQuery, if you don't return false, the dialog box is opened at the top of the page. When you return false, the dialog box is opened where you clicked the entry in the listing.

<pre>        $linkstart = "<a href=\"#\" onclick=\"show_file('network.fill.php?id=" . $a_network['net_id'] . "');jQuery('#dialogUpdate').dialog('open');return false;\">";
        $linkend   = "</a>";</pre>

The update jQuery code is added to the head section of the editor framework script generally after the create jQuery code.

Make sure you change the button text and mysql script that's being called.

<pre>  $( "#dialogUpdate" ).dialog({
    autoOpen: false,
    modal: true,
    height: 300,
    width: 640,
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
          show_file('network.mysql.php?update=-1');
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Update Network",
        click: function() {
          update_file('network.mysql.php', 1);
          $( this ).dialog( "close" );
        }
      },
      {
        text: "Add Network",
        click: function() {
          update_file('network.mysql.php', 0);
          $( this ).dialog( "close" );
        }
      }
    ]
  });</pre>

====Dialog Boxes====

The dialog boxes go at the bottom of the editor framework just above the footer code.

<pre><div id="dialogCreate" title="Add Network">

<form name="createDialog">

<input type="hidden" name="id" value="0">

<table class="ui-styled-table">
<tr>
  <td class="ui-widget-content">IPv4 Network: <input type="text" name="net_ipv4" size="18"></td>
</tr>
<tr>
  <td class="ui-widget-content">IPv6 Network: <input type="text" name="net_ipv6" size="48"></td>
</tr>

</table>

</form>

</div></pre>

And the update dialog box. The main difference here is the addition of the form which is used by the fill script to populate the dialog box, and the addition of the id value which is populated by the fill script and then is passed to the mysql script for processing.

<pre><div id="dialogUpdate" title="Edit Network">

<form name="updateDialog">

<input type="hidden" name="id" value="0">

<table class="ui-styled-table">
<tr>
  <td class="ui-widget-content">IPv4 Network: <input type="text" name="net_ipv4" size="18"></td>
</tr>
<tr>
  <td class="ui-widget-content">IPv6 Network: <input type="text" name="net_ipv6" size="48"></td>
</tr>
</table>

</form>

</div></pre>






