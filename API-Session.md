
***Session***
----
**session add**
----
  _Create new session_

*  **Params**
   * `name [string]` - user defined name for session
   * `path [string]` - where to auto-save session file
   * `sample_rate [int]` - sampling rate for audio files and playback/record in session
 
* **Sample Call:**
  `session create sample sample.proj 48000`

* **Success Response:**
  * **Content:** `{"data":{"id":"2"},"status":0}`

**session remove**
----
  _Remove session and all linked tracks_

*  **Params**
   * `session_id [int]`
 
* **Sample Call:**
  `session remove 1`

**session info**
----
  _Get information from current session_

* **Success Response:**
  * **Content:** `{"data":{"name":"sample","path":"sample.proj","sample rate":48000,"tracks":[1,2,3]},"status":0}`

* **Sample Call:**
  `session info`
