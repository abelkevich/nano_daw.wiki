
***Fragment***
----
**fragment add**
----
  _Create new fragment and link it to audio_

*  **Params**
   * `track_id [int]` - track id
   * `audio_id [int]` - audio id
 
* **Sample Call:**
  `fragment add 2 1`

* **Success Response:**
  * **Content:** `{"data":{"id":"3"},"status":0}`


**fragment remove**
----
  _Remove fragment_

*  **Params**
   * `fragment_id [int]`
 
* **Sample Call:**
  `fragment remove 2`

**fragment info**
----
  _Get information about fragment_

*  **Params**
   * `fragment_id [int]`

* **Success Response:**
  * **Content:** `{"data":{"path":"C:\\audio_samples\\piano.wav","size":7950527},"status":0}`

* **Sample Call:**
  `fragment info 1`

**fragment list**
----
  _List all available fragments_

* **Success Response:**
  * **Content:** `{"data":[{"audio":1,"id":3},{"audio":2,"id":4}],"status":0}`

* **Sample Call:**
  `fragment list`

**fragment crop**
----
  _Crop fragment_

*  **Params**
   * `fragment_id [int]`
   * `crop_from [int]` - ms
   * `crop_to [int]` - ms

* **Sample Call:**
  `fragment crop 3 0 30000`

**fragment offset**
----
  _Offset fragment_

*  **Params**
   * `fragment_id [int]`
   * `offset [int]` - ms

* **Sample Call:**
  `fragment offset 3 200`