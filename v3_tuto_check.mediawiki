<H1>Policy tutorial: checking data integrity</h1>

= Presentation =
This tutorial explains how to setup a ''checksum'' policy to regularly check the contents of files and possibly detect data corruption.

The principle of this policy is to compute the checksum of files and store them in the robinhood database. Next time a file is checked, if the file doesn't seam to have changed (same mtime, same size), it should have the same checksum. If not, the file may be corrupted and its checksum status is marked as 'failed' in robinhood DB.

You can easily get a summary of the checksum status of filesystem entries, and list the entries for each status.

= Configuration =

== Policy declaration ==
* Include 'check.inc' in your config file to define the 'checksum' policy:

 %include "includes/check.inc"

== File classes ==

* Specify your policy targets as fileclasses. Fileclass definitions must be based on rather static criteria (like owner, path, group...). They should NOT be based on time criteria (age of last access, last modification, etc.): time-based criteria will be specified in policy rules.
Examples:
 
 fileclass important_files {
     definition { type == file and name == "*.data"
                  and tree == "/path/to/important_data" }
 }

* Define the following fileclass that will help you to define you policy rules:

 fileclass never_checked {
    # never checked => last_check == 0.
    # 'output' stands for previous command stdout
    definition { checksum.last_check == 0 or checksum.output == "" }
    # don't display this fileclass in --classinfo reports.
    report = no;
 }

== Policy rules ==

* Then specify checksum rules. In the following example, we run the initial checksum computation after 1day, and recheck entries weekly:
 checksum_rules {
    # simple filters to optimize policy run
    ignore { last_check < 1d }
    ignore { last_mod < 1d }

    rule initial_check {
        target_fileclass = never_checked;
        condition { last_mod > 1d }
    }

    rule default {
       condition { last_mod > 1d and last_check > 7d }
    }
 }

== Policy triggers ==
If you plan to automatically trigger the cleanup policy (regularly, or when the filesystem is full) you need to define policy triggers.

You can trigger the cleanup policy in the following cases:
* When the filesystem is over a high threshold (in terms of space used or total number of entries). This is done by a '''global_usage''' trigger. The cleanup policy stops when the specified low threshold is reached.
Example:
 cleanup_trigger {
     trigger_on = global_usage;
     high_threshold_pct = 80%;
     low_threshold_pct = 75%;
     check_interval = 15min;
 }

* In the case of Lustre, when a given OST usage is over a threshold. In this case, the cleanup policy will only apply to the entries on this OST. This is achieved by defining a '''ost_usage''' threshold. The cleanup policy stops when the specified low threshold is reached for the OST.
Example:
 cleanup_trigger {
     trigger_on = ost_usage;
     high_threshold_pct = 80%;
     low_threshold_pct = 75%;
     check_interval = 15min;
 }

* When a user or group exceeds a given usage threshold (in volume or entries). This is done by '''user_usage''' and '''group_usage''' thresholds. In this case, the policy only applies to entries of the given user or group. The cleanup policy stops when the specified low threshold is reached for the user or group. This trigger can be optionally restricted to a given set of groups (see example below).
 cleanup_trigger {
     trigger_on = group_usage(foo*,project01*);
     high_threshold_vol = 105TB;
     low_threshold_vol = 100TB;
     check_interval = 1d;
 }

= Running the policy =
== From command line ==

* Run a daemon that regularly check the triggers and apply the policies when necessary:
<tt>robinhood --run=cleanup -d</tt>

* Check cleanup triggers and eventually apply the policy. The program exits after checking all policy triggers.
<tt>robinhood --run=cleanup --once</tt>

* Match policy rules for all entries. The program exits when the policy run is complete.
<tt>robinhood --run=cleanup --target=all</tt>

* Match policy rules for a subset of entries:
** Example 1: apply policy to user 'foo':
<tt>robinhood --run=cleanup --target=user:foo</tt>
** Example 2: apply policy to fileclass 'small':
<tt>robinhood --run=cleanup --target=class:small</tt>

* Limit the number of deleted entries:
** Example 1: delete 100TB of data
<tt>robinhood --run=cleanup --target=all --max-count=1000</tt>
** Example 2: delete 1000 files in OST 23
<tt>robinhood --run=cleanup --target=ost:23 --max-count=1000</tt>
** Example 3: delete entries until the FS usage is 80%
<tt>robinhood --run=cleanup --target=all --target-usage=80</tt>

== Using robinhood service ==
To make robinhood daemon run the ''cleanup'' policy when you start robinhood service:
* Edit <tt>/etc/sysconfig/robinhood</tt> (or <tt>/etc/sysconfig/robinhood.''fsname''</tt> on RHEL7)
* Append <tt>--run=cleanup</tt> to <tt>RBH_OPT</tt> (if the --run option is already present, add it to the list of run arguments, e.g. <tt>--run=policy1,cleanup</tt>).
* Start (or restart) robinhood service:
** On RHEL6: <tt>service robinhood restart</tt>
** On RHEL7: <tt>systemctl restart robinhood[@''fsname'']</tt>

= Processing checksums on multiple hosts =