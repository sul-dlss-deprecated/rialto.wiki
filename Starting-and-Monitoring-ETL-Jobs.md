To manually kick off an ETL job or monitor progress:

```
ssh rialto@rialto-etl-prod
screen -ls # to see which screens may be running
crontab -l # to review the commands needed to run the various jobs and see where the data files are being stored

screen -r grants # to re-attach to the grants screen (for example)
screen -S pubs # to start a new screen for pubs (for example)
```
Reminder, to close a screen out, type `exit` -- to detach from a screen and leave it running, use ctrl-a, ctrl-d.  [Screen shortcut reference](http://aperiodic.net/screen/quick_reference)

ETL Jobs will store data in the `data` subfolder under the current deployed app, e.g. `/opt/app/rialto/rialto/current/data/raw`   Monitor the data folders to see the new content coming in.  You can also tail the logs in the `log` directory of the current deployed app, e.g. `/opt/app/rialto/rialto/current/log`.  Note that the log folder is not shared between deploys, so log files from jobs run on previously deployed code will be in the previously deployed code's folder.

