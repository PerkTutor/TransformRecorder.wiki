# Transform Recorder

The Transform Recorder module is part of the [Perk Tutor](https://github.com/PerkTutor/PerkTutor/wiki) extension. The purpose of the Transform Recorder module is to record and save tool trajectories associated with needle-based interventions.

### To record a tracked procedure:
1. Select the transforms to record using the "Transform Selection(s)" combo box.
1. To begin recording the transforms, press the "Start" button. The status will change from "Waiting" to "Recording" if the transform recording has been successfully started.
1. To stop recording the transfroms, press the "Stop" button. The status will change from "Recording" to "Waiting" if the transform recording has been successfully stopped.
1. To save the recorded transforms, press the "Save" button. The procedure will be saved in the XML file format specified below.
1. To clear the buffer of recorded transforms, press the "Clear" button.

### To add messages to a tracked procedure:
1. Begin recording a tracked procedure, as described above.
1. To add a message, press the "Add Message" button, and enter the name of the message. The message will be recorded at the time the "Add Message" button was pressed.
1. To remove a message, select the desired message. Press the "Remove Message" button.
1. To clear all messages, press the "Clear Messages button.

### Saved procedure XML file format:
```xml
<TransformRecorderLog>
  <log DeviceName="Name_Of_Tracked_Tool" TimeStampNSec="??" TimeStampSec="??" transform="?? ... ??" type="transform" />
  ...
  <log DeviceName="Name_Of_Tracked_Tool" TimeStampNSec="??" TimeStampSec="??" transform="?? ... ??" type="transform" />
  <log TimeStampSec="??" TimeStampNSec="??" type="message" message="Name_Of_Message_1" />
  ...
  <log TimeStampSec="??" TimeStampNSec="??" type="message" message="Name_Of_Message_M" />
</TransformRecorderLog>
```
Note: The string "??" is used to represent a number.