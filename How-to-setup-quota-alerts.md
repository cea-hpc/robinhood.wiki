## Setting up quota alerts (without purging files)

* 1) Define a purge trigger on user or group usage in the config file, and activate "alert_high" parameter.

Example:

    Purge_Trigger {
      # this quota applies to the given set of users (wildcards allowed)
      trigger_on         = user_usage(foo, charlie, project*);
      high_threshold_vol = 1TB;
      low_threshold_vol  = 900GB;
      check_interval     = 1d ;
      alert_high = yes;
    }


* 2) Then, you can run robinhood with the "--check-thresholds" option after you scanned.
This will result in checking triggers without purging, and send a notification when a user quota is exceeded.

Examples:

* for a daily/weekly one-shot command, execute:<br>
<code>robinhood --scan --check-watermarks --once</code>
* for an ever-running daemon:
 * in /etc/sysconfig/robinhood, set:<br>
<code>RBH_OPT="--scan --check-watermarks --detach"</code>
 * then start the daemon:<br> <code>service robinhood start</code>
