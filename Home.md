Welcome to the IOS_SPEECH_RECOGNITION!

1st DRAFT --------------

First we need to import the framework  Speech

We create an AVAudio engine 

Because when tap on the button the app  create the audio session so we need to make sure there is no audio session already running .
By activation the audiosession we make the system ware of our request for the audio input which microphone or any other device
If the session is already use by something else music another app or a call the session with throw an error  so out function need to implement a trow protocol 

When the session is active the system with save the inputpath which is the type of input whether it is a speaker microphone headphone mic connected (A)

We also create a speech recognition request to receive the transcription from our speech .this recognition request will provide the transcription to be display in our textview 

You can set the request to ReportPartialresults to true to have result return as they are recognized  or use shouldGroupAccessibilityChildren wait (B)

This is the most important as of today ios 13 app does not require online access to execute and speech recognition . So 
( c)


The device start the recognition by recording from the input device  in sample which is saved to a buffer. When the buffer is full the app send that buffer  to the  request object which like an array use the append method to collect all the audio sample  and send them to a recognition system



So we can configure the microphone input to have longer buffer size and intall tap like this  (D)


