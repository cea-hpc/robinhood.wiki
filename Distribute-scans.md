Robinhood allows an optional path as --scan argument, which allows scanning only a part of the namespace.
This feature can be used to parallelize the namespace scan accross multiple filesystem clients.

* Make your usual robinhood config available to all nodes that will run the scan. Make sure the database host is designed by its hostname (i.e. not "localhost").
* Make sure the database is accessible from all those nodes. You can use "rbh-config" helper:
   rbh-config test_db <db_name> <password>
* Determine a balanced partitioning of filesystem top-level directories to be distributed to the robinhood scanning commands.
For example:
   client1: /fs/dir1 and /fs/dir2
   client2: /fs/dir3/A
   client3: /fs/dir3/B
* Run robinhood commands:
  client1: robinhood --scan=/fs/dir1 --no-gc ; robinhood --scan=/fs/dir2 --no-gc
  client2: robinhood --scan=/fs/dir3/A --no-gc
  client3: robinhood --scan=/fs/dir3/B --no-gc

Note: Specifying --no-gc in very important in this use-case.