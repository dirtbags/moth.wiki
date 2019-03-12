This page used to talk about all the files MOTHv2 dropped in the `state` directory.

MOTHv3 pre-generates as much as possible in a separate "maintenance" routine. This is handed out verbatim whenever anyone comes asking, so very little code is executed. If you have to restart MOTH, it has to rebuild everything, but that's not really a big deal and should take under 500ms on most platforms.