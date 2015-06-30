# Personal Stuff

## Using Rally dev

To do your reporting:
* Log into Rally dev
* Click the house in the top taskbar. Then click "timesheet"
* Click the item in the taskbar to the left of the house and select "Nice" in the drop-down list.
* Go to the week for which you are doing reporting. Click "Add my tasks" (to make sure you have all your current tasks available). The tasks that will be added (if not already present) are the ones existing in the current iteration that have you as owner. There can only be one owner per task so if you need to work on the same task as somebody else, you need to duplicate the task so you can each be owner of a copy.
* If the task you need to book time to is not present, it either means that the task does not exist or that you are not owner of the task. You first need to find (or create) the user-story that should contain your task. If that user-story exists in another iteration than the one you are reporting to, you need to move the US to where you need it. If you are reporting to a previous iteration (what, are you late???) and the US has already been moved to the current iteration, you can move the US back to where you need to report, add the task you need, go and book time to the task (after having done "Add my tasks"), and then go back to the US and move it back to the current iteration. All this can be done via the "Portfolio | Portfolio Items" menu. Use the looking glass in the top right corner to find the US you need.
* Once you are on the right US, you can move it to another iteration if needed by changing the combo-box in the middle of the screen (in the "Schedule" pane) and clicking "Done" in the top right corner.
* Then you click the "Tasks" tab in the upper left corner to get to ... the tasks tab. Here you can add a new task by entering its name in the "New task" field on the upper left side. Then you click "add with details" and on the new screen that appears, you set the owner in the top right corner. Then "done" or "save" or ...
* Then you go back to your timesheet, click "Add my tasks", and the task should appear. Remember, that if this whole thing concerns a previous iteration, you must then book some time to the new task to "fix it" to the previous iteration, and then go back to the US and change its iteration back to the current one - unless the US actually belonged to the previous iteration.


## TP-Link TD-W8970 modem/router with Free

How to set up a TP-Link modem/router to work on a Free ADSL connection when your Freebox is dead and you are waiting for a new one?

* First, check whether your modem supports VDSL2 (and not "just" ADSL2+). If it doesn't, you should first switch your line to ADSL2+ via your "Espace abonné" on https://subscribe.free.fr/login/
  * Go to "Ma Freebox"
  * Go to "Gestion de la synchronisation en VDSL2"
  * Make sure you are in mode "désactivé"
* Get your IP address from Free ("Espace abonné" -> "Ma Freebox" -> "Afficher mon adresse IP")
* Connect modem to DSL cable (RJ11)
* Connect modem to power
* Turn on modem
* The "fork" light on the modem (the second light from the left just next to the power light) should start flashing first slowly, then quickly, then slowly again, then quickly again and then finally stay fully lit. If you reach the fully lit phase, it means the modem has succeeded in connecting to ADSL.
* Connect a PC to the modem via an ethernet cable (or via WiFi if you know the password of the modem's WiFi)
* Open a web browser
* Go to tplinkmodem.net (CHECK THIS) - you should now get the configuration interface
* Log in with admin/admin
* Go to "Quick Setup" (at the top of the menu on the left)
* You can attempt an automatic setup, but it probably won't work
* If automatic setup doesn't work, select country France and Paris time.
* On the next screen you need to:
  * select your ISP. Choose "Free (VC-MUX)" (CHECK THIS), the fourth option (I think)
  * set VPI to 8 and VCI to 36 (not 35)
  * set connection type (???) to IPoA
* On the next screen you need to set the various IP addresses
  * Your IP address obtained from Free: a.b.c.d (values reused for Gateway)
  * Subnet Mask: 255.255.255.0
  * Gateway: a.b.c.254
  * DNS Server: 212.27.40.240
  * Secondary DNS Server: 212.27.40.241
* Click OK and wait a little - you should see a check-list being checked. Last item (WiFi) might take a little time. When done, your connection should work.

Information obtained at:
* http://forum.universfreebox.com/viewtopic.php?p=430522
* http://www.universfreebox.com/article/13252/Configurer-un-modem-ADSL-2-en-attendant-sa-Freebox-Revolution

How to get your files on the HD of your Freebox when connection is dead
* BEFORE YOU LOSE YOUR CONNECTION (I.E. TODAY!!!): Setup access to your box from the outside. If it makes you feel safer, use a very long complicated password that you store somewhere safe.
* When your connection dies (either because your subscription has expired or because lightning has struck somewhere close to you), you connect your Freebox directly to your PC with a RJ45 cable.
* Then make sure your Freebox is ping'able on the default address: 192.168.0.254 - if it isn't either the cable is badly connected or you're screwed because you changed the IP address of your box and you forgot to write it down...
* Using your favorite web-browser, connect to http://192.168.0.254 - you will get a message saying that there is a problem with the connection. There should be a red "Free" button in the lower left corner. Click that.
* By default you will be connected as guest. By trying to access something that would normally be protected, you should be asked for your credentials. This will be the credentials used for access from the outside. Once you are in, you should have access to a place where you can get hold of your files and another place, where you can format the hard disk of the box. Formatting your hard disk is a good idea if you a asked to send your box back to Free and you have personal or pirated (what??) stuff on the box.
* Outdated explanation: http://laselec.net/recuperer-ses-fichier-sur-le-disque-de-la-freebox-v6-apres-resiliation/