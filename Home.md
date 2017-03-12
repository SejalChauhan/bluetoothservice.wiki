Welcome to the bluetoothservice wiki!

Check if the bluetooth device is being detected. ```hciconfig hci0 dev``` Ensure that is it UP ```hciconfig hci0 up``` The klein framework will invoke bluez stack's scan implementation and return the results in JSON format.
