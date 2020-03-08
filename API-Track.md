
***Track***
----
**track add**
----
  _Create new track_

*  **Params**
   * `session_id [int]` - session id
   * `name [string]` - track name
 
* **Sample Call:**
  `track add 1 guitar`

* **Success Response:**
  * **Content:** `{"data":{"id":"2"},"status":0}`


**track remove**
----
  _Remove track and all linked fragments_

*  **Params**
   * `track_id [int]`
 
* **Sample Call:**
  `track remove 1`

**track info**
----
  _Get information about track_

*  **Params**
   * `track_id [int]`

* **Success Response:**
  * **Content:** `{"data":{"fragments":[3,4],"gain":0,"level":0,"mute":false,"name":"guitar","solo":false},"status":0}`

* **Sample Call:**
  `track info 1`

**track list**
----
  _List all available tracks_

* **Success Response:**
  * **Content:** `{"data":[{"id":5,"name":"guitar"},{"id":6,"name":"piano"}],"status":0}`

* **Sample Call:**
  `track list`

**track mute**
----
  _Toggle mute_

*  **Params**
   * `track_id [int]`

* **Sample Call:**
  `track mute 3`

**track solo**
----
  _Toggle solo_

*  **Params**
   * `track_id [int]`

* **Sample Call:**
  `track solo 3`

**track gain**
----
  _Set gain_

*  **Params**
   * `track_id [int]`
   * `gain [int]` - gain in range from 0 to 100

* **Sample Call:**
  `track gain 3 77`

**track level**
----
  _Set level_

*  **Params**
   * `track_id [int]`
   * `level [int]` - level in range from 0 to 100

* **Sample Call:**
  `track level 3 100`

**track pan**
----
  _Set panorama_

*  **Params**
   * `track_id [int]`
   * `pan [int]` - value in range from -100 to 100

* **Sample Call:**
  `track pan 3 0`