
***Audio***
----
**audio add**
----
  _Load new audio item_

*  **Params**
   * `path [string]` - path to audio file
 
* **Sample Call:**
  `audio add samples\piano.wav`

* **Notes:**
  _Now supporting only wav files_

* **Success Response:**
  * **Content:** `{"data":{"id":"1"},"status":0}`


**audio remove**
----
  _Unload audio_

*  **Params**
   * `audio_id [int]`
 
* **Sample Call:**
  `audio remove 1`

**audio info**
----
  _Get information from audio item_

*  **Params**
   * `audio_id [int]`

* **Success Response:**
  * **Content:** `{"data":{"path":"C:\\audio_samples\\piano.wav","size":7950527},"status":0}`

* **Sample Call:**
  `audio info 1`
