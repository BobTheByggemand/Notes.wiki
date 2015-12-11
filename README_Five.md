# Digital Barriers FIVE

## Introduction

This document gives a short description of how to install and integrate the Digital Barriers FIVE API implementation into the NIST FIVE framework.  The Digital Barriers implementation is based on our video analytics SDK called _Papillon_.

## Installing the SDK

The SDK is a compressed archive and can be uncompressed with the usual Linux command, i.e.

  * _unzip libFIVE_digitalbarriers\_V\_07.zip_
  
This will create a directory _libFIVE_digitalbarriers\_V\_07_ with all the relevant header files, libraries and data.

From now on the full-path of the SDK install directory will be refered to as _${PAPILLON\_INSTALL\_DIR}_.  As an example, if a user called 'derek' has uncompressed the archive into his home directory then the _${PAPILLON\_INSTALL\_DIR}_ would be _/home/derek/libFIVE_digitalbarriers\_V\_07_.

 
## The SDK Structure

The _${PAPILLON\_INSTALL\_DIR}_ has a few child directories.  For the FIVE integration the following are the most important.

 * _include_ - the include files, including our implementation of the FIVE API.
 * _lib_ - the library files required for linking and run-time.
 * _fiveValidation_ - a working copy of the fiveValidation framework provided by NIST.
  
## Using the SDK

First, set the _PAPILLON\_INSTALL\_DIR_ (for example, in bash shell)

 * export _PAPILLON\_INSTALL\_DIR=/home/derek/libFIVE_digitalbarriers\_V\_07_  (set as appropriate)

It is important to set the _LD\_LIBRARY\_PATH_ to where all the libraries are located for both linking and run-time.

 * export _LD\_LIBRARY\_PATH=${PAPILLON\_INSTALL\_DIR}/lib:${LD\_LIBRARY\_PATH}_

In your main program add the following include

  * _include "PapillonFive.h"_
   
For compilation, the following include path needs to be added the compiler include path.

 * _${PAPILLON\_INSTALL\_DIR}/include_
 
The following location needs to be provided to the linker

 * _${PAPILLON_INSTALL_DIR}/lib_
 
and the corresponding binary library file
 
  * _libFIVE\_digitalbarriers\_V\_07.so_
 
## The FIVE Validation Test
 
A copy of the FIVE Validation framework provided by NIST has been included in the _${PAPILLON\_INSTALL\_DIR}/fiveValidation_ directory. This includes

 * The modified Makefile and main.cpp that enabled the test framework to compile
 * The pre-compiled binary _five\_video\_main_
 * Pre-computed results for the three video scenarios
 
## The Configuration Directory

For many of the FIVE initialisation functions a configuration directory needs to be provided.  In all cases, this is simply the location of _{PAPILLON\_INSTALL\_DIR}_.

## External Dependancies

The SDK relies upon some third-party dependencies.  These have been collected together as shared libraries and placed in the _${PAPILLON\_INSTALL\_DIR}/lib_ directory.  For this reason it is important that the _LD\_LIBRARY\_PATH_ is set correctly.  This software has been tested on a minimal install of Cent OS 7 x64.

## Error Handling
 
Every effort has been made to catch all exceptions and error codes should be returned as required.  No vendor specific vendor codes were used in our implementation of the FIVE API.
 
## Licencing

No licencing mechanism has been installed and no limits are in place.
 
## Threaded Behaviour

For this submission all threading has been turned off, and no process will use more than one thread.
 
## Support

For support please contact 

 * kieron.messer@digitalbarriers.com
 * +33 (0) 492 38 84 30
