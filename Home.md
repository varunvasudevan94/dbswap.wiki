dbswap is an efficient and an easy way to protect your database. It is ideal for medium scale databases which is highly susceptible to changes. It maintains a periodic record of the data in the form of script and stores the changes between the current data and the previous data with the help of git. Neat User Interface and fast implementation in C allows on to keep track of changes in the database. If some mishap takes place you can always revert your data.


gcc `pkg-config gtk+-2.0 --cflags` user_interface.c -o hello_world_gtk `pkg-config gtk+-2.0 --libs`