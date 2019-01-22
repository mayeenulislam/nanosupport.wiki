It's easy to have all the NanoSupport Tickets and Knowledgebase articles be transferred from one installation to another.

# Export from Parent Installation
In your WordPress admin panel, proceed to **Tools &raquo; Export**, and _choose_ `Tickets` and `Knowledgebase` one at a time, and hit the <kbd>Download Export File</kbd> button.

![wordpress-export-nanosupport-tickets-knowledgebase](https://user-images.githubusercontent.com/4551598/51507460-43aef300-1e1b-11e9-9c28-59aa73aad4aa.png)

You will get two (2) WXR (`.xml`) files.

# Import in Next Installation

## Step 1 - Install WordPress Installer plugin if not installed
In your destination WordPress installation, in admin panel, proceed to **Tools &raquo; Import**, and _click_ on the "Install Now" link under WordPress, if the WordPress importer plugin is not installed. If you have the plugin installed, you can proceed to the Step 2.

![wordpress-import-nanosupport-tickets-knowledgebase](https://user-images.githubusercontent.com/4551598/51507479-55909600-1e1b-11e9-9025-ae221030e658.png)

## Step 2 - Run the Importer
Hit the "Run Importer" link under WordPress.

![wordpress-import-nanosupport-tickets-knowledgebase-run-importer](https://user-images.githubusercontent.com/4551598/51507609-de0f3680-1e1b-11e9-9426-607fd1887dd3.png)

## Step 3 - Choose the `.xml` file
On the new window saying "Import WordPress", browse one of the `.xml` file and hit the <kbd>Upload file and import</kbd> button.

![wordpress-import-nanosupport-tickets](https://user-images.githubusercontent.com/4551598/51507753-8f15d100-1e1c-11e9-8f84-6568f6ff2f2c.png)

## Step 4 - Choose your choices and Import
On the new window:<br>
under "Assign Authors" you can either
* do nothing, if you want to proceed with the existing users, or
* you can create new user by providing a username on the textbox under each of the users, or
* you can choose someone existing from the dropdown menu
to assign the tickets (or Knowledgebase docs).

under "Import Attachments"<br>
make sure the _check_ ☑️ *Download and import file attachments* checkbox to import all the media files you have with your tickets (and/or Knowledgebase docs)

and finally hit the <kbd>Submit</kbd> button to start importing

![wordpress-import-nanosupport-ticket-knowledgebase-data-files](https://user-images.githubusercontent.com/4551598/51507835-f3d12b80-1e1c-11e9-9f7e-c0ad35e0fa59.png)

> **Disclaimer** WordPress importer has its own necessity, like php allowed memory, maximum execution time etc. If you find any error during the importing process, make sure to consult the [WordPress Import Codex page](https://codex.wordpress.org/Importing_Content#WordPress), and [WordPress Importer plugin repository](https://wordpress.org/plugins/wordpress-importer/) for necessary instructions.