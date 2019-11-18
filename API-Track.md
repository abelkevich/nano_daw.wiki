
***Track***
----
**track add**
----
  _Create new track_

*  **Params**
   * `name [string]` - track name
 
* **Sample Call:**
  `track add guitar`

* **Success Response:**
  * **Content:** `{"data":{"id":"1"},"status":0}`


**track remove**
----
  _Remove track_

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

**track link**
----
  _Link fragment to track_

*  **Params**
   * `track_id [int]`
   * `fragment_id [int]`

* **Sample Call:**
  `fragment link 5 1`

**track unlink**
----
  _Unlink fragment from track_

*  **Params**
   * `track_id [int]`
   * `fragment_id [int]`

* **Sample Call:**
  `fragment unlink 5 1`

**fragment mute**
----
  _Toggle mute_

*  **Params**
   * `track_id [int]`

* **Sample Call:**
  `track mute 3`

**fragment solo**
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

**track volume**
----
  _Set volume_

*  **Params**
   * `track_id [int]`
   * `volume [int]` - volume in range from 0 to 100

* **Sample Call:**
  `track volume 3 100`

**track pan**
----
  _Set panorama_

*  **Params**
   * `track_id [int]`
   * `pan [int]` - value in range from -100 to 100

* **Sample Call:**
  `track pan 3 0`