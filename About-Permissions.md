Some users have asked about why some of my add-ons have certain permissions. Some of the permissions listed on the Firefox Add-ons website look very scary, like the _Access your data for all websites_ permission used by many add-ons. In the interest of full transparency, the permissions used by this extension are detailed below:

## Access your data for outlook.send
When you click an email link, it will open the website _outlook.send_ (which doesn't actually exist). When Firefox tries to load outlook.send, it tells the add-on. The add-on forces Firefox to stop loading the website and grabs the message data from the link that you clicked. The add-on then formats it so that it works properly with the Outlook website and loads the appropriate Outlook website for you.

## Access browser tabs
This permission simply allows the add-on to open the appropriate Outlook website in a new tab and close any accidental duplicate tabs that may be created.

This also allows the add-on to save the message to temporary storage if you are not signed into Outlook and then send the message data back to the Outlook website once you are signed in.