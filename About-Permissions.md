Some users have asked about why some of my add-ons have certain permissions. Some of the permissions listed on the Firefox Add-ons website look very scary, like the _Access your data for all websites_ permission used by many add-ons. In the interest of full transparency, the permissions used by this extension are detailed below:

## Access your data for outlook.com
Since this add-on supports both the personal and business versions of the Outlook website, clicking an email link doesn't directly load the Outlook website. Instead, the add-on detects when you click an email link and stops the page from loading. Then it uses your settings to determine which version of Outlook to send you to or, if you have set it to always ask, it will send you to the selection page. The add-on requires permission to detect when you click an email link.

This permission also helps the add-on insert the email data even if you aren't logged in, since the Outlook website loses the email data during the login process. The add-on is able to detect when you are not signed in, at which point it detects when you do sign in so that it can resend the email data. **This add-on is not able to capture your login credentials.**

## Access browser tabs
This permission simply allows the add-on to open the appropriate Outlook website in a new tab and close any accidental duplicate tabs that may be created.

This also allows the add-on to save the message to temporary storage if you are not signed into Outlook and then send the message data back to the Outlook website once you are signed in.

## Access your data for all websites *(Optional)*
This permission is only required if you are using the feature that puts a "send email" button in the Firefox context menu. You will be asked to grant this permission if you activate that feature. This permission simply allows the add-on to read the text that you have highlighted on a website so that it can create an email to send to that address.