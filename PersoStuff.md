# Personal Stuff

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