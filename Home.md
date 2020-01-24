# After Vagrant Ran Successfully ...

So, the vagrant setup has deployed sw360, but unfortunately, there is some major issue: With Liferay, certain configuration need to be applied manually in the UI. If you would know how to import *.lar files and apply some setting from the command line (without implementing an approach based on HTML testing frameworks, like selenium), please let us know.

Until then, some tasks need to be done manually, after everything has been built up:

* import *.lar files
* set password policies not to change after first login (it is annoying when developing)
* set the default area to be SW360 when users login to liferay
* apply some more settings, like users cannot create accounts on their own

# Step by Step

After successful installation, the screen should look like this. If there is weird html output without images and plain text, then likely some port settings did not work and the pages generated have wrong URLs inside.

[[screenshots/Screenshot 2020-01-24 at 14.38.53.png]]
[[screenshots/Screenshot 2020-01-24 at 14.39.06.png]]
[[screenshots/Screenshot 2020-01-24 at 14.39.06.png]]

[[screenshots/Screenshot 2020-01-24 at 14.39.56.png]]
[[screenshots/Screenshot 2020-01-24 at 14.43.32.png]]
[[screenshots/Screenshot 2020-01-24 at 14.46.49.png]]

[[screenshots/Screenshot 2020-01-24 at 14.47.03.png]]

[[screenshots/Screenshot 2020-01-24 at 14.49.41.png]]

[[screenshots/Screenshot 2020-01-24 at 14.51.10.png]]

[[screenshots/Screenshot 2020-01-24 at 14.51.21.png]]

[[screenshots/Screenshot 2020-01-24 at 14.52.14.png]]
[[screenshots/Screenshot 2020-01-24 at 14.52.23.png]]

[[screenshots/Screenshot 2020-01-24 at 14.52.36.png]]

[[screenshots/Screenshot 2020-01-24 at 14.52.58.png]]

[[screenshots/Screenshot 2020-01-24 at 14.53.01.png]]

[[screenshots/Screenshot 2020-01-24 at 14.53.04.png]]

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