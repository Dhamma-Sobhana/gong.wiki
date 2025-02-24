# Manually play gong

Gong can be played manually by using a remote device.

The device has a button and and LED that is giving feedback.

By default gong is activated by pressing and holding the button for 2 seconds. While holding the button pressed the LED will blink faster and faster until it stays on. The LED stays on as long as the gong is being played.

To cancel a currently playing gong, press the button when the LED is shining.

# Check device status

The gong system is running on multiple single-board computers in different locations. For the gong to be played everywhere all devices must be operational.

<img width="615" alt="image" src="https://github.com/user-attachments/assets/719a1bb2-ecc7-47cd-a5ff-3d68505898ba" />

About every minute the server asks which clients are available and updates its list. If a device has not responded in 2 minutes the status of the device is set to Warning. If it has not responded in 10 minutes the status is set to Failed and a message is logged to Sentry Error Monitoring. From Sentry e-mails can be sent out to appropriate users to take action.

<img width="459" alt="image" src="https://github.com/user-attachments/assets/820a9b54-1b09-4e40-806d-bc891030f5f7" />
