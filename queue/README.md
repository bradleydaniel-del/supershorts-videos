# Backup queue

`backup.json` lists finished Shorts that are NOT yet scheduled on YouTube. Slots are Pacific time.

- The backup task (cloud, no laptop) posts a listed Short through Metricool only when its slot is within the next 24 hours.
- Before uploading a listed Short in YouTube Studio, the laptop run removes its row here and pushes. It leaves any Short whose slot is 24 hours away or less to the backup.
- A Short is therefore never posted twice. Rows whose slot has passed are ignored.
