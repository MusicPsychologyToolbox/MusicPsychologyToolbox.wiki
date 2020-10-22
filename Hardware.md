This part describes the hardware componets and how to put them together to the whole system.

**Airflow**

Use the following schematics to put everything togehter. You can use the system with 3.3 volt or with 5 volt. 5 volt would be better for the operational amplifier. Just put the wire on the 3.3 or 5 volt pin of the arduino.

<img src = https://user-images.githubusercontent.com/34189957/48801138-e22fb280-ed0b-11e8-8f5b-35375d50188a.jpg width="470" height="400">

The circuit is built with a breadboard which is glued to the under plate of the case. 

<img src = https://user-images.githubusercontent.com/34189957/48801184-fffd1780-ed0b-11e8-8487-e04a12efb1f1.jpg width="470" height="300">

The system rests on the participant's back. Therefore a backpack was made, but if the wires are long enough and the participant does not need to move around, you can put the system on a table. If the wires are too long, you will get flattened curves, because the resistance increases.

<img src = https://user-images.githubusercontent.com/34189957/40443087-7d09ef58-5ec5-11e8-9023-0bb82e8de03d.jpg width="470" height="700">
<img src = https://user-images.githubusercontent.com/34189957/40443675-63923632-5ec7-11e8-952d-c8133a86d989.jpg width="470" height="600">

The respiration is measured with  NTC's for each nostril and one for the mouth. One end of all three NTC's is connected with the power wire and the other end has it's own wire to get the data separated for eath nostril and the mouth in three columns in the csv. 
The NTC's sit in a 3D printed case (shiny green in the following picture) wich allows to change the thermistors if they are broken and also change their position for adapting to different nose types (Donwload file: Airflow_Nose_Case.FCStd). The nose sensor consists of four rows of single row female headers that are soldered to the wires accordingly.  You can also use it without the 3D printed case and connect the rows of connectors with a shrinking tube. 

**Pulse** 

To use the pulse sensor just connect the three wires as explained at the pulse sensor website.

This picture shows you the whole System:

<img src = https://user-images.githubusercontent.com/34189957/43101942-077ad25e-8eca-11e8-9b63-06e9aff1651f.jpg width="470" height="340">

**Button:**

If you push the button you will hear a tone from the beeper. Simultaneously in the column anterior the sensor data you will get a "-1". This is useful if you want to synchronize audio and video files made with different equipment.
