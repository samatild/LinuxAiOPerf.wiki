# Requirements for the Linux collector script

The collector script is compatible with most modern Linux distributions
as it uses standard OS commands to collect data.

It has been tested with the following Linux distributions:

-   Ubuntu 18.04
-   Ubuntu 20.04
-   CentOS 7
-   CentOS 8
-   Red Hat Enterprise Linux 7
-   Red Hat Enterprise Linux 8
-   SUSE Linux Enterprise Server 15
-   SUSE Linux Enterprise Server 12
-   Rocky Linux
-   
**NOT SUPPORTED (YET!)**

-   Debian 11 / 12

:information_source: **Mandatory:** sysstat and iotop packages are required for the script to execute. If they are not installed, the script will install them automatically. If the script is not able to install them, it will exit with an error message.

# Requirements for the Web Application

The web application was built using Flask and utilizes HTML5 for its design. Therefore, it is compatible with any modern web browser.

:information_source: However, the developer highly recommends using Mozilla Firefox. This is because Firefox has superior in-page caching capabilities, which enhances the browsing experience when loading counters into the report. 