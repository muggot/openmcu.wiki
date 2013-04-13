### Notes for OpenMCU-ru
-----------------

Roger Hardiman, 20 June 2001
Updated by Craig Southeren, 6 March 2006
Updated by Andrey Varnavskiy, 2010 - 2012


### 1. Introduction
---------------

OpenMCU-ru is the fork of original OpenMCU with a lot of new features. OpenMCU is a simple Mutli Conference Unit (Multipoint Control Unit) using the H.323 and SIP protocols. It requires special version of H323plus library modified by Varnavskiy Andrey Ivanovich. It is known to run on Linux and FreeBSD and should run on any platform supported by H323plus.


### 2. Features
-----------

The code contains the following features:

- configured by a web interface on port 1420 (use http://host:1420 access)

- requires no codec hardware to operate

- supports G.711, G.722, G.723, G.726, G.728, G.729, SILK, SPEEX and other plugin audio conecs supported by H323plus

- supports H.261, H.263, H.263+ and H.264 video up to Full HD 1080P with caching

- can accept multiple connections simultaneously

- several different conferences can be taking place at the same time using the 'rooms' feature

- display statistics on calls in progress

- initiate calls from the MCU to remote endpoints.


### 3. Operation
------------

OpenMCU-ru works by setting up a listener process, and then waiting for incoming connections.

Whenever an incoming connection is established, it determines which conference is required via the 'rooms' feature and adds the call to that conference.

You call the MCU using the format "room_name@server_name"
eg using MyPhone I type
  meeting1@mcu.myservers.com

New rooms are created automatically and there is a default room for people who do not specify a room or cannot specify a room (eg NetMeeting). The default room is called room101.

You hear the audio and see the video from the other users. You can set up the voice activation, change screen layout and etc from Room Control Page via the web interface.