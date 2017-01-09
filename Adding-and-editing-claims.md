### Add a new claim
<img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094529/c98d05dc-8a90-11e6-8a54-83b705d68033.png" />

0. get some [proof that you own the claim](https://www.reddit.com/r/devotedmap/comments/5mxn8b/new_claims_must_include_proof_of_usage/)
1. open the menu at the top right
2. click `Add a claim`
3. start clicking on the map to add corners
4. set the claim name and a nice color, it should be different from other nearby claims
5. when you are done, copy the `Claim JSON`
  <img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094558/e7762e7a-8a90-11e6-9657-187ef58e43fe.png" />
  and [post it on /r/DevotedMap](https://www.reddit.com/r/devotedmap/submit?selftext=true), example:

```
{"name":"Aquila","color":"#0099ff","positions":[ ... ]}
```

### Edit a claim
<img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094535/d19cfe80-8a90-11e6-9d69-37a0be8a165a.png" />

0. if you're claiming new land, get some [proof that you own it](https://www.reddit.com/r/devotedmap/comments/5mxn8b/new_claims_must_include_proof_of_usage/)
1. click on the claim to open its popup
2. on the popup, click `edit` to open the editor
3. edit the claim
    - drag the corners
    - click corners to delete them
    - use the marker in the middle of a line to add a new corner on that line
    - <img align="right" src="https://cdn.discordapp.com/attachments/227826595757293570/233921223522779138/2016-10-07-135852_319x318_scrot.png" />
      click `Add another polygon` if you want to claim an area not connected to your previous claim
4. when you are done, post the `Claim JSON` in a **new post** as outlined above; do not edit a previous post!

### Notes
- when you reload the page, all changes will be lost, so make sure to copy the JSON
- load a claim by pasting its JSON into the `Claim JSON` field, you can use this for "backing up" and restoring your claim while you edit, or to set coordinates to a "nice" value
- the coordinates in the JSON are ordered `[z, x]`, because `lat, long` is an international standard for map coordinates