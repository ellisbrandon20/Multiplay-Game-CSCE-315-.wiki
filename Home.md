Welcome to the IntenseDefense wiki!

How to run the game ("real" commands start with capital letter)

1. Be sure you are connected to VPN even if you are on the schools wifi
2. Open two Putty/Terminal
3. Move one putty/terminal to IntenseDefenseP2D1 folder
Move another putty/terminal to static folder inside IntenseDefenseP2D1 folder
4. In the first putty/terminal, run “node web_server.js”
In the second putty/terminal, run “node ws_server.js”
5. If either putty/terminal encounters EADDRINUSE error, then try changing the port number to something else close, then try running it again.
5a. For first putty/terminal, open web_server.js and change 1300# (i.e. 13007) to another
5b. For second putty/terminal, open ws_server.js and change 1199# (i.e. 11998) to another.
6. Open a web browser (preferably Google Chrome as we don’t know how our game works in another browser, yet) and type “compute.cse.tamu.edu:port#/static/withPhaser.html” where “port#” should be replaced by the port number from web_server.js (in step 4-a), 1300#.
