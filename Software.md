The project consists of two software components:
1. Sketch for the Arduino-board (see different versions for different purpose
1. Python script for recording the data as csv-file via Raspberry Pi

**Arduino Sketch:**

There are three versions of the sketch right now:

    airflow_timeOne2.ino
    airflow_MsTimer2.ino
    AirflowPulseFinale.ino

With the first version, airflow_timeOne2.ino, you get just a continuous value of milliseconds as a timestamp. It uses TimerOne library. For documentation of TimerOne see https://www.pjrc.com/teensy/td_libs_TimerOne.html In line 31 set the sample rate to your desired value.

The second version, airflow_MsTimer2.ino, gives you the timestamp in hours, minutes, seconds and milliseconds.

The AirflowPulseFinale.ino records additionally the pulse curve with the pulse sensor (see https://pulsesensor.com/) which you can use to detect heart beat.

**Python script:**

Script to record the data as csv-file using ttylog on Raspberry Pi. The use of the raspberry camera module is also implemented. It also records the heart beat. The Midi signal you find in a separate file created by the record.sh.

Usage: `./record.sh 60` to run it for 60 seconds.


