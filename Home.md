## ![robinhood logo](http://robinhood.sourceforge.net/images/logo_rh.gif) Robinhood Policy Engine

Robinhood Policy Engine is a versatile tool to manage contents of large file systems. It maintains a replicate of filesystem medatada in a database that can be queried at will. It makes it possible to schedule mass action on filesystem entries by defining attribute-based policies, provides fast 'find' and 'du' enhanced clones, gives to administrators an overall view of filesystem contents through its web UI and command line tools.  
It supports any POSIX filesystem and implements advanced features for  [Lustre](https://wiki.hpdd.intel.com) filesystems (list/purge files per OST or pool, read MDT changelogs...)

Originally developped for HPC, it has been designed to perform all its tasks in parallel, so it is particularly adapted for running on large filesystems with millions of entries and petabytes of data. But of course, you can take benefits of all its features for managing smaller filesystems, like '/tmp' of workstations.

Robinhood is distributed under the [CeCILL-C](http://www.cecill.info/licences/Licence_CeCILL-C_V1-en.html) license, which is a French transposition of the [GNU LGPL](http://www.gnu.org/licenses/lgpl.html) and is fully LGPL-compatible. 

### Main features
* Policy Engine: schedule actions on filesystem entries according to admin-defined criteria, based on entry attributes.
* User/group usage accounting, including file size profiling.
* Extra-fast 'du' and 'find' clones.
* Customizable alerts on filesystem entries.
* Aware of Lustre OSTs and pools.
* Filesystem disaster recovery tools.

### Event
This year's **[[Robinhood User Group|RUG2016]]** will take place on **September 19th, 2016**, Paris, France.
 
[Registration](https://rug2016.wufoo.com/forms/robinhood-user-group-registration-form/) is now open!
 
[[More details|RUG2016]]

### Resources
* Download the newest version: [robinhood 3.0-alpha1](http://sourceforge.net/projects/robinhood/files/robinhood/3.0-alpha1) (2015/12/16)
* Download the latest stable version: [robinhood 2.5.5](http://sourceforge.net/projects/robinhood/files/robinhood/2.5.5) (2015/06/09)
* [[Online documentation|Documentation]]
* [Quick tour (pdf slides)](http://lustre.ornl.gov/ecosystem-2015/documents/LustreEco2015-Leibovici.pdf)
* [[Contributing]]
* [Browse code](http://github.com/cea-hpc/robinhood)
* Checkout git repository: `git clone https://github.com/cea-hpc/robinhood.git`
* [[ChangeLog]]
* [Roadmap](http://github.com/cea-hpc/robinhood/milestones)

### Get support
* Send a mail to the support mailing list: robinhood-support@lists.sf.net

### Mailing lists
Get updated by subscribing those mailing lists:
* [robinhood-news](http://lists.sourceforge.net/lists/listinfo/robinhood-news): announcement of new releases.
* [robinhood-support](http://lists.sourceforge.net/lists/listinfo/robinhood-support): user discussions and support.

Get involved in robinhood development:
* [robinhood-devel](http://lists.sourceforge.net/lists/listinfo/robinhood-devel): design and coding discussions.
