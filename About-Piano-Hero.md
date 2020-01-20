Piano Hero is a system that allows user to learn the piano by using their own keyboard, and a strip of LED lights that blink in sequence according to what notes should be played for a particular song. Users can choose a wav file and have it converted to a MIDI file using our own built online service.
## Components:
* LED Strip - will be placed on top of the user's piano keyboard
* Microcontroller - connected to the LED strip by wire, and to the user's PC by WiFi, its main function is to use a loaded MIDI file to light up the corresponding LEDs on the strip
* Desktop App - desktop application acting as the user interface between the keyboard and the online file conversion service.
* Online Wav to MIDI File Converter - a cloud service using Tensorflow to convert a wav file that the user uploads into a MIDI file

##  Features include:
* Ability to select a wav file and convert it to a MIDI file using our own built online service
* Load pre-existing MIDI files from the PC onto the external microcontroller
* Select a speed at which to play the song from the desktop app

## Additional Information
* **Setup Guide** - learn how to get Piano Hero setup and running
* **Technical Overview** - a section geared towards giving the specific technical information about Piano Hero
