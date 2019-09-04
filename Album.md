# Album
### An album object

[![INFO](https://img.shields.io/badge/-INFO-blue.svg?style=for-the-badge)](#INFO) [![ACTIONS](https://img.shields.io/badge/-ACTIONS-blue.svg?style=for-the-badge)](#ACTIONS) [![ALBUM METHODS](https://img.shields.io/badge/-ALBUM%20METHODS-blue.svg?style=for-the-badge)](#album-methods)

#### <ins>INFO</ins>
Retrieve information from an album

```javascript
deezer.get("album",{id: "302127"}) //will retrieve information from album #302127
```
Result : 

|Name|Description|Type|
|--- |--- |--- |
|id|The Deezer album id|int|
|title|The album title|string|
|upc|The album UPC|string|
|link|The url of the album on Deezer|url|
|share|The share link of the album on Deezer|url|
|cover|The url of the album's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'|url|
|cover_small|The url of the album's cover in size small.|url|
|cover_medium|The url of the album's cover in size medium.|url|
|cover_big|The url of the album's cover in size big.|url|
|cover_xl|The url of the album's cover in size xl.|url|
|genre_id|The album's first genre id (You should use the genre list instead). NB : -1 for not found|int|
|genres|List of genre object|list|
|label|The album's label name|string|
|nb_tracks||int|
|duration|The album's duration (seconds)|int|
|fans|The number of album's Fans|int|
|rating|The album's rate|int|
|release_date|The album's release date|date|
|record_type|The record type of the album (EP / ALBUM / etc..)|string|
|available||boolean|
|alternative|Return an alternative album object if the current album is not available|object|
|tracklist|API Link to the tracklist of this album|url|
|explicit_lyrics|Whether the album contains explicit lyrics|boolean|
|explicit_content_lyrics|The explicit content lyrics values (0:Not Explicit; 1:Explicit; 2:Unknown; 3:Edited; 4:Partially Explicit (Album "lyrics" only); 5:Partially Unknown (Album "lyrics" only); 6:No Advice Available; 7:Partially No Advice Available (Album "lyrics" only))|int|
|explicit_content_cover|The explicit cover values (0:Not Explicit; 1:Explicit; 2:Unknown; 3:Edited; 4:Partially Explicit (Album "lyrics" only); 5:Partially Unknown (Album "lyrics" only); 6:No Advice Available; 7:Partially No Advice Available (Album "lyrics" only))|int|
|contributors|Return a list of contributors on the album|list|
|artist|artist object containing : id, name, picture, picture_small, picture_medium, picture_big, picture_xl|object|
|tracks|list of track|list|
|id|The track's Deezer id|int|
|readable|true if the track is readable in the player for the current user|boolean|
|title|The track's fulltitle|string|
|title_short|The track's short title|string|
|title_version|The track version|string|
|link|The url of the track on Deezer|url|
|duration|The track's duration in seconds|int|
|rank|The track's Deezer rank|int|
|explicit_lyrics|Whether the track contains explicit lyrics|boolean|
|preview|The url of track's preview file. This file contains the first 30 seconds of the track|url|
|artist|artist object containing : id, name|object|


#### <ins>ACTIONS</ins>
<table>
<thead>
    <tr>
        <th>Usage</th>
        <th>Description</th>
        <th colspan="3">Required params</th>
    </tr>
</thead>
<tbody>
                    <tr>
        <td rowspan="2"><code>deezer.post("album",{id:"album_id",note:"your note"});</code></td>
        <td rowspan="2">Rate the album</td>
                            <td>note<br></td>
        <td>An int [1-5]<br></td>
        <td>int<br></td>
    </tr>
<tr>
<td>id<br></td>
<td>The album id<br></td>
<td>int<br></td>
</tr>
</tbody>
</table>

### Related actions
##### user / albums

<table>
<thead>
<tr>
<th>Usage</th>

<th>Description</th>
<th colspan="3">Required params</th>
</tr>
</thead>
<tbody>

<tr>
<td><code>deezer.post("user",{method:"albums",album_id:"album_id"})</code></td>
<td>Add an album to the user's library</td>
                    <td>album_id<br></td>
<td>The id of the album<br></td>
<td>int<br></td>
</tr>
            <tr>
<td><code>deezer.delete("user",{method:"albums",album_id:"album_id"})</code></td>

<td>Remove an album from the user's library</td>
                    <td>album_id<br></td>
<td>The id of the album<br></td>
<td>int<br></td>
</tr>

</tbody>
</table>

#### <ins>ALBUM METHODS</ins>
- ### comments:
    #### <ins>Description</ins>
    Return a list of album's comments. Represented by an array of Comment objects

    ```javascript
    deezer.get("album",{method:"comments",id: "302127"}) //will retrieve comments from album #302127
    ```

    #### <ins>Result</ins>

    <table class="table table-bordered table-striped">
		<thead>
			<tr>
				<th class="col1">Name</th>
				<th class="col2">Description</th>
				<th class="col3">Type</th>
			</tr>
		</thead>
		<tbody>
			<tr><td style="padding-left: 8px">id</td><td>The comment's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">text</td><td>The content of the comment</td><td>string</td></tr><tr><td style="padding-left: 8px">date</td><td>The date the comment was posted</td><td>timestamp</td></tr><tr><td style="padding-left: 8px">author</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/user" title="user" class="general">user</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl</td><td>object</td></tr>		</tbody>
	</table>

- ### fans:
    #### <ins>Description</ins>
    Return a list of album's fans. Represented by an array of User objects

    ```javascript
    deezer.get("album",{method:"fans",id: "302127"})
    ```

    #### <ins>Result</ins>

    <table class="table table-bordered table-striped">
		<thead>
			<tr>
				<th class="col1">Name</th>
				<th class="col2">Description</th>
				<th class="col3">Type</th>
			</tr>
		</thead>
		<tbody>
			<tr><td style="padding-left: 8px">id</td><td>The user's Deezer ID</td><td>int</td></tr><tr><td style="padding-left: 8px">name</td><td>The user's Deezer nickname</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the profil for the user on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the user's profil picture. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the user's profil picture in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the user's profil picture in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the user's profil picture in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the user's profil picture in size xl.</td><td>url</td></tr>		</tbody>
	</table>

- ### tracks:
    #### <ins>Description</ins>
    Return a list of album's tracks. Represented by an array of Track objects

    ```javascript
    deezer.get("album",{method:"tracks",id: "302127"})
    ```

    #### <ins>Result</ins>

    <table class="table table-bordered table-striped">
		<thead>
			<tr>
				<th class="col1">Name</th>
				<th class="col2">Description</th>
				<th class="col3">Type</th>
			</tr>
		</thead>
		<tbody>
			<tr><td style="padding-left: 8px">id</td><td>The track's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">readable</td><td>true if the track is readable in the player for the current user</td><td>boolean</td></tr><tr><td style="padding-left: 8px">title</td><td>The track's fulltitle</td><td>string</td></tr><tr><td style="padding-left: 8px">title_short</td><td>The track's short title</td><td>string</td></tr><tr><td style="padding-left: 8px">title_version</td><td>The track version</td><td>string</td></tr><tr><td style="padding-left: 8px">isrc</td><td>The track isrc</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the track on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">duration</td><td>The track's duration in seconds</td><td>int</td></tr><tr><td style="padding-left: 8px">track_position</td><td>The position of the track in its album</td><td>int</td></tr><tr><td style="padding-left: 8px">disk_number</td><td>The track's album's disk number</td><td>int</td></tr><tr><td style="padding-left: 8px">rank</td><td>The track's Deezer rank</td><td>int</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the track contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 8px">preview</td><td>The url of track's preview file. This file contains the first 30 seconds of the track</td><td>url</td></tr><tr><td style="padding-left: 8px">alternative</td><td>Return an alternative readable track if the current track is not readable</td><td>track</td></tr><tr><td style="padding-left: 8px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name</td><td>object</td></tr>		</tbody>
	</table>