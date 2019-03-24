## Frontend Routes
Our components are organized as follows:

* `Root`
     * `App`
          * `NavBar`
          * `Main Component`
          * `Audio Control bar`

The following routes, defined in App, will render components between the NavBar and Audio Control bar.

* `/`
     * `Splash`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/discover`
     * `RecordingIndex`
* `/:username` 
     * `UserRecordingIndex`
          * `UserRecordingIndexItem`
* `/recording/:recording_id` 
     * `Recording` 
* `/recording/:recording_id/edit` 
     * `EditRecording` 
* `/recording/upload` 
     * `UploadRecording` 
