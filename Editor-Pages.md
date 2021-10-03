### Overview

This article provides direction on the creation of a set of scripts used to edit some aspect of the Inventory. It provides standards and examples so the page creation can be done efficiently and consistently.

### Description

There are generally 4 php scripts used to create an editor with the potential of a 5th for any function that needs to toggle or edit in place information.

1. [Main Editing Page](Main Editing Page) - This script is the framework and is what is displayed to the user.
1. [Delete Page](Delete Page) - This script received the id of the item and deletes it.
1. [Form Fill Page](Form Fill Page) - This script fills in the Update Dialog box with information from the selected item.
1. [MySQL Save and Display Page](MySQL Save and Display Page) - This script adds or updates the new or selected data and then builds the table to be passed back to the framework to be displayed.
1. [Toggle Page](Toggle Page) - In some cases you can check a box or edit a field on the fly in which case this script accepts the request and toggles the information. Examples are the tagging system and the Inventory edit page.



* [Calling MySQL](Calling MySQL)
* [Dialog Boxes](Dialog Boxes)
* [User Interface](User Interface)
