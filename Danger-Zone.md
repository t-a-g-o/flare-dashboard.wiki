# Danger Zone on the Secrets page

## What is the Danger Zone?
This tile will simply delete your identifiers.txt file forcing you regenerate your identifiers. In order to make new identifiers you need to run the watcher script again and choose no for the restore backup. Resetting your identifiers will also make it impossible for any old account that is already registered to be decrypted on the client side, meaning the account is basically **voided** along with any other user before the reset

You should really only ever change your identifiers if you have to change the WebDAV authentication link in the config. This would only happen if you migrate to a new domain and are forced to change your database link. Other than this rare situation you generally want to keep the same identifiers after ones are created in order to maintain all accounts.

## What do I do after clicking delete?
After you click delete and you see the success message, you need to go into the server and stop the python watcher script. Run the script again (always in sudo) and you will be asked to restore the identifiers backup, type "n" then enter to say no to this and create new identifiers.