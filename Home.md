# Starting SW360 for the First Time

So, the vagrant setup has deployed sw360, but unfortunately, there is some major issue: With Liferay, certain configuration need to be applied manually in the UI. If you would know how to import *.lar files and apply some setting from the command line (without implementing an approach based on HTML testing frameworks, like selenium), please let us know.

Until then, some tasks need to be done manually, after everything has been built up:

* import *.lar files
* set password policies not to change after first login (it is annoying when developing)
* set the default area to be SW360 when users login to liferay
* apply some more settings, like users cannot create accounts on their own

# Step by Step

After successful installation, the screen should look like this. If there is weird html output without images and plain text, then likely some port settings did not work and the pages generated have wrong URLs inside.

[[screenshots/Screenshot 2020-01-24 at 14.38.53.png]]

Sign in at the icon at the upper left corner. If you did not change the values in `configuration.rb`the default login is `setup@sw360.org` and `sw360fossy`.

[[screenshots/Screenshot 2020-01-24 at 14.39.06.png]]

Go into the control panel area which can be unfold by clicking in the upper left corner. In this area, go for Users > Password Policies and disable `change Required` if you wish to do so. Click on Save to save the selection.

[[screenshots/Screenshot 2020-01-24 at 14.39.56.png]]

Then, in `Configuration` >  `Instance Settings` > `Users` > `Default User Associations` to enter SW360 and apply it also to existing users. Click on Save to save the selection.

[[screenshots/Screenshot 2020-01-24 at 14.43.32.png]]

Then, in `Configuration` >  `Instance Settings` > `User Authentication` > `General` to disable all kind of auto login to make sure only authenticated users can log in.

[[screenshots/Screenshot 2020-01-24 at 14.46.49.png]]

Then, in the `SW360` area >  `Publishing` > `Import` klick on the plus sign in order to import the *.lar file for public pages.

[[screenshots/Screenshot 2020-01-24 at 14.47.03.png]]

As for import settings, follow the selection as shown on the screenshot.

[[screenshots/Screenshot 2020-01-24 at 14.49.41.png]]

It is very important that for the `PublicPages.lar` file the selection `Public Pages` is made.

[[screenshots/Screenshot 2020-01-24 at 14.51.10.png]]

Importing permission makes sure that pages are visible according to users rights. For public pages, it is irrelevant at the moment.

[[screenshots/Screenshot 2020-01-24 at 14.52.14.png]]

Overwriting and the write as current user needs to be selected.

[[screenshots/Screenshot 2020-01-24 at 14.51.21.png]]

After successful importing the following view should appear.

[[screenshots/Screenshot 2020-01-24 at 14.52.23.png]]

The same steps shall be repeated for the `PrivatePages.lar` file.

[[screenshots/Screenshot 2020-01-24 at 14.52.36.png]]

Make sure that `Private Pages` is selected. Follow the other selections made as shown on the screenshots.

[[screenshots/Screenshot 2020-01-24 at 14.52.58.png]]

Importing permissions ...

[[screenshots/Screenshot 2020-01-24 at 14.53.01.png]]

Mirror with overwriting, use the current author ...

[[screenshots/Screenshot 2020-01-24 at 14.53.04.png]]

Then the successful result should be shown like this: 

[[screenshots/Screenshot 2020-01-24 at 14.54.14.png]]


[[screenshots/Screenshot 2020-01-24 at 14.54.38.png]]
[[screenshots/Screenshot 2020-01-24 at 14.54.55.png]]

[[screenshots/Screenshot 2020-01-24 at 14.55.00.png]]

[[screenshots/Screenshot 2020-01-24 at 14.55.12.png]]

[[screenshots/Screenshot 2020-01-24 at 14.55.38.png]]

[[screenshots/Screenshot 2020-01-24 at 14.55.59.png]]

[[screenshots/Screenshot 2020-01-24 at 14.56.06.png]]
[[screenshots/Screenshot 2020-01-24 at 14.56.16.png]]
[[screenshots/Screenshot 2020-01-24 at 14.56.33.png]]
[[screenshots/Screenshot 2020-01-24 at 14.57.08.png]]