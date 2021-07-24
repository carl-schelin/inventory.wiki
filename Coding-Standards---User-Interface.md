===Overview===

This is a more generic article on the various editor and manager requirements to ensure a consistent experience for the user.

===Delete Column===

The width of the Delete Column in editors is set to 160 pixels.

===Delete Button===

The Delete process is a button.

<pre>
$linkdel   = "<input type=\"button\" value=\"Remove\" onclick=\"delete_line('network.del.php?id=" . $a_network['net_id'] . "');\">";
</pre>

===Edit Link===

The Edit Link calls the fill script that fills out the updateDialog dialog box.

<pre>
$linkstart = "<a href=\"#\" onclick=\"show_file('network.fill.php?id=" . $a_network['net_id'] . "');jQuery('#dialogUpdate').dialog('open');return false;\">";
</pre>

In order to have the dialog box display where the user currently has the page positioned, after the open dialog function, return false.

