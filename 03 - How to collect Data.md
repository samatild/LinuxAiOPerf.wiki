# Quick start 

Directly download script from github page and execute it:
```bash	
# Download
wget https://raw.githubusercontent.com/samatild/LinuxAiOPerf/main/build/linux_aio_perfcheck.sh
 
# Make it executable
sudo chmod +x linux_aio_perfcheck.sh
 
# Run it
sudo ./linux_aio_perfcheck.sh
```
Once the script executes, it will display a welcome screen with a
**MENU** where the user can select the **MODE** that data is going to be
collected.

![A computer screen with text and images Description automatically
generated](media/03_quickstart.png)

# Run Modes

| **Run Mode**  | **What it does**                                                                                                                                                                                                   | **For what occasion**                                        |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Live Data** | It will collect data right away during a timespan from 10-900sec                                                                                                                                                   | Problem is happening now                                     |
| **Watchdog**  | It will setup a watchdog that will keep an eye for resource Utilization. Auto or Manual modes available                                                                                                            | For when you don't know when the problem is going to happen. |
| **Cron**      | It will setup a cronjob based on user instructions. There are 2 different cronjobs: Recurrent will repeat the collection based on user section. Not Recurrent will trigger the data collection at a specific time. | For when you know when the problem happens.                  |

## Live Data (Run mode 1)

The Live Data feature is designed to gather data immediately upon activation. It will prompt the user for confirmation and request the duration for which the data should be collected. 
:arrow_right: **The report will be based on current metrics and will not contain historical data.**

**Timespan:** From 10 seconds to 900 seconds (5 Minutes)

![](media/03_mode1livedata.png)


## Watchdog (Run mode 2)

Watchdog is intended for scenarios where the user doesn't know **when** the problem is going to happen.

-   If the user knows what resource is affected, he can decide which resource to monitor.
-   Users can also define a custom Threshold to monitor each resource (ex: 100% of CPU). On this mode, the user can select the duration of the collection between 1 and 300 seconds.
-   Default options will monitor CPU, Memory and Disk activity and will trigger the collection at 80% with the default duration of 60 seconds.

:warning: **WARNING:** Setting up a resource watchdog will run a separate process in the background. This process will monitor CPU, memory, and disk IO utilization until threshold is reached.


### Watchdog - Auto

This sub-mode will:
-   Monitor CPU, Memory and Disk IO
-   Threshold: > 80% for any of the associated resources
-   Duration: 60 seconds

Whenever the conditions above are met, watchdog will trigger a report collecting for 60 seconds duration and exit.

### Watchdog - Manual

This sub-mode gives the user the ability to choose which resources to monitor and the corresponding thresholds to trigger the report capture.

**User Inputs:**

-   Monitor CPU: Select if you wish to include CPU monitoring on the
    watchdog. Value calculated from CPU (per core) utilization.
    Threshold from 0-100% can be selected.

-   Monitor Memory: Select if you wish to include memory monitoring.
    Value is calculated by the non-free %util memory. Threshold from
    0-100% can be selected.

-   Monitor Disk IO: Select if you wish to monitor Disk IO. The %util
    value of iostat is used to calculate how much disk usage is
    currently happening. It will trigger **[ANY]** available
    disk. Threshold from 0-100% can be selected.

### Watchdog - Examples

Outlined below are several scenarios illustrating the significant impact
of using the watchdog feature. It's important to emphasize that
watchdog features are particularly beneficial when the user may not know
the exact timing of an issue but is aware of its consequences.

Example 1: High CPU Utilization (Manual Mode)
---------------------------------------------

*"I have High CPU utilization from time to time, but I can't specify
when it happens."*

For the scenario above we will set up a CPU watchdog that will trigger
whenever CPU utilization is above 80%:

-   **Mode** Manual
-   **Monitor CPU?** Yes
-   **Set CPU threshold (0-100)** 80
-   **Monitor Memory?** No
-   **Monitor Disk IO?** No
-   **Duration:** Desired report duration in Seconds

This is how the output is going to be after setting up the CPU watchdog.
Here we can see that we have a new associated PID 16069 that will be
responsible for monitoring the selected resource types:

![Watchdog Example 1](media/03_watchdogex1.png)


The watchdog PID will run in system background and initiate a report
capture once the threshold value is reached. From the screenshot below,
we can see that the watchdog was triggered and that it collected a 60
second report.

![Watchdog Example 2](media/03_watchdogex2.png)

It is expected that the report contains the associated resource
exhaustion. You can upload the report to the web app and analyze which
process was responsible for High CPU utilization. 

Example 2: High Resource Utilization (Auto Mode)
------------------------------------------------

*"From time to time I have high resource utilization, but I don't know why, neither I know when it's going to happen."*

It's a common scenario where we might not fully understand what's
affecting our system, necessitating the collection of comprehensive
information to diagnose the issue. Further, it's often the case that
the timing of these issues is unpredictable. Under such circumstances,
running the watchdog in AUTO mode proves to be highly effective. This
mode continuously monitors the system, capturing valuable data when
problems arise, thus providing a targeted approach to identifying and
resolving the issue.

For the scenario above we will set up AUTO watchdog mode, this will
trigger if any resource exceeds an 80% threshold.

![Watchdog Example 3](media/03_watchdogex3.png)

Like the previous example, we can see that it also generates an
associated process that will act as a watchdog and monitor the
associated resources.

Here, I manually allocated more than 80% of my system memory, and
immediately the watchdog initiated a capture. The default duration for
AUTO mode is 60 seconds and it can't be changed.

![Watchdog Example 4](media/03_watchdogex4.png)

## Cronjob (Run mode 3)

The Cron feature of the Linux AIO Performance Checker is particularly
designed for instances where a user can predict when a system issue will
occur. Upon selection of this feature, users will be prompted to specify
whether the cronjob should be set up to run recurrently (such as every
hour or every day) or just once. The cronjob is then configured and
executed in accordance with the user\'s preference. This functionality
ensures that data collection coincides with the anticipated occurrence
of the system issue, thereby facilitating efficient problem
identification and resolution.

:warning: **WARNING:** cronjobs are not automatically removed once added via the script. It’s the user responsibility to manually delete the created cronjobs using “crontab -e”.

:information_source: **ATTENTION:** Once the cronjob is set up, a cron entry will be added to root user crontab which will collect at the time specified by the user.

### Cronjob Setup - Recurrent 

Recurrent cronjob will repeat the report collection with a specific
interval. Example: Collect every 5 minutes.

-   **Do you want the job to run recurrently?** Yes
-   **Enter the hour - Every (0-23) hours:** Specify at which hour of
    the clock
-   **and (0-60) Minutes:** Specify at which minutes of the clock
-   **Duration:** Report collection duration in seconds

![Cronjob Example 1](media/03_cronjobex1.png)


### Cronjob Setup - at Specific time 

A fixed custom time for collection can be specified. In this case, the
report will be collected based on the single cron entry:

The user will be prompted to enter the scheduled based on the UNIX
standard cron entry system:

![Cronjob Example 2](media/03_cronjobex2.png)

:bulb: **Hint:** If you need some visual assistance setting up the time in the right crontab format, visit [https://crontab.guru/](https://crontab.guru/) the quick and simple editor for cron schedule expressions by Cronitor.

-   **Do you want the job to run recurrently?** No
-   **Insert Time:** Use \* \* \* \* \* format illustrated above.
-   **Duration** Report collection duration.

This will setup a cron entry based on the time that you requested on the
user root crontab:

![Cronjob Example 3](media/03_cronjobex3.png)
