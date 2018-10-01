# Developer Documentation

## Build Instructions
The project can be built using Android Studio standard settings.

## Application Architecture
The application consists of multiple RecognizedActivities that interact with a Recognizer
service with assistance from a SpeechResultListener.

### RecognizedActivity
RecognizedActivity is an extension of AppCompatActivity that contains extra function-
ality for keeping the Recognizer service running in the correct mode throughout Activity
switching and Dialog popups. In each implementation the method ’setup()’ needs to be
called in its ’onCreate()’ method. Each RecognizedActivity needs to have an ImageBut-
ton in its layout with the id recognizerStatus and a listener that implements the method
’onSpeechResult()’. ’setup()’ will add functionality to these for you as well as binding
the Recognizer.

### Recognizer
Recognizer is a Service that implements a CMUSphinx interpreter to interpret speech
from a user and use the interpretations to control a RecognizedActivity. It is important
that the Recognizer is able to switch between different modes of search to represent the
RecognizedActivity that the user is currently interacting with. It does this by switch-
ing between ’grammar’ files written in JSpeech Grammar Format. These files tell the
interpreter what words and in what order it should expect them.

### SpeechResultListener
SpeechResultListener listens for events in the Recognizer Service and informs the cur-
rent RecognizedActivity that they have happened. It contains code that maintains the
RecognizedActivity’s recognizerButton such as swapping the image and initiating ani-
mations. The most important method is onSpeechResult() which informs the Activity
that there is a new speech result for it to fetch. This method is abstract and needs to be
implemented in each individual Activity and should contain code to handle each speech
command the Activity can expect to find.

## Open Source components
The code for the speech recognizer setup/permissions/asset copying is taken almost
directly from the pocketSphinx demo application here: https://github.com/cmusphinx/pocketsphinx-android-demo

The phoneme definitions in our nktd.dic file are selectively taken from the cmudict-en-
us.dict file in that same demo.

The acoustic model we use is provided by CMUSphinx at sourceforge.net

The game FrozenBubble taken from https://github.com/kthakore/frozen-bubble

The game 2048 taken from https://github.com/BuddyBuild/2048-Android