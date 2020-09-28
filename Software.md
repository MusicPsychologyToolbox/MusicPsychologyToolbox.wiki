The project consists of two software components:
1. Sketch for the Arduino-board (see different versions for different purposes)
2. For data recording there are two possibilities:
* Python script for recording the data as csv-files via Raspberry Pi
* mpt-chart for live view, data and audio recording 

**Arduino Sketch:**
The scetch mtp-basic.ino records airflow and the pulse curve with the pulse sensor which you can use to detect heart beat or heart rate variability.

**Python script:**

Script to record the data as csv-file using ttylog on Raspberry Pi. The use of the raspberry camera module is also implemented. It also records the heart beat. The Midi signal you find in a separate file created by the record.sh.

Usage: `./record.sh 60` to run it for 60 seconds.


