# To give remote access to a Linux machine #

## On Linux (server) machine ##

* Set password with ``vncpasswd``
* Start server with ``vncserver -geometry 1280x1024``, where ``1280x1024`` refers to the size of the desktop. It should correspond to the window size you want to use on the client computer.
* Kill running server with ``vncserver -kill :1``, where ``:1`` is the ID of the desktop on which the VNC server is running. The desktop ID is displayed on the console when you start the server.
* Sometimes vncserver crashes and leaves a lock file. If you start a new instance of the server, it will use the next available desktop ID. If you want to avoid this, you must find a remove the lock file...

## On Windows (client) machine ##

* Run TightVNC Viewer.
* Fill ``Remote Host`` field with <IP address>:<desktop ID> of the server and desktop on which VNC server is running. The desktop ID is often 1, but not when you have had a VNC server crash and have forgotten to remove the orphaned lock file...
* Click ``Connect``
* In the dialog, enter the password that was previously set on the server with the command ``vncpasswd``