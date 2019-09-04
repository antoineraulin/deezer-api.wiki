# Artist
### An artist object

[![INFO](https://img.shields.io/badge/-INFO-blue.svg?style=for-the-badge)](#INFO) [![ACTIONS](https://img.shields.io/badge/-ACTIONS-blue.svg?style=for-the-badge)](#ACTIONS) [![ARTIST METHODS](https://img.shields.io/badge/-ARTIST%20METHODS-blue.svg?style=for-the-badge)](#artist-methods)

#### <ins>INFO</ins>
Retrieve information from an album

```javascript
deezer.get("artist",{id: "27"}) //will retrieve information from artist #27
```
Result : 
<table class="table table-bordered table-striped">
<thead>
    <tr>
        <th class="col1">Name</th>
        <th class="col2">Description</th>
        <th class="col3">Type</th>
    </tr>
</thead>
<tbody><tr><td style="padding-left: 8px">id</td><td>The artist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">name</td><td>The artist's name</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the artist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">share</td><td>The share link of the artist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the artist picture. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the artist picture in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the artist picture in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the artist picture in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the artist picture in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">nb_album</td><td>The number of artist's albums</td><td>int</td></tr><tr><td style="padding-left: 8px">nb_fan</td><td>The number of artist's fans</td><td>int</td></tr><tr><td style="padding-left: 8px">radio</td><td>true if the artist has a smartradio</td><td>boolean</td></tr><tr><td style="padding-left: 8px">tracklist</td><td>API Link to the top of this artist</td><td>url</td></tr>		</tbody></table>


#### <ins>ACTIONS</ins>


### Related actions
##### user / artists

<table class="table table-bordered table-striped">
<thead>
<tr>
<th class="col1">Usage</th>
<th class="col2">Description</th>
<th class="col3" colspan="3">Required params</th>
</tr>
</thead>
<tbody>

<tr>
<td><code>deezer.post("user",{method:"artists",artist_id:"artist_id"})</code></td>
<td>Add an artist to the user's favorites</td>
<td>artist_id<br></td>
<td>The id of the artist<br></td>
<td>int<br></td>
</tr>
<tr>
<td><code>deezer.delete("user",{method:"artists",artist_id:"artist_id"})</code></td>

<td>Remove an artist from the user's favorites</td>
<td>artist_id<br></td>
<td>The id of the artist<br></td>
<td>int<br></td>
</tr>

</tbody>
</table>

#### <ins>ARTIST METHODS</ins>
- ### top:
    #### <ins>Description</ins>
    Get the top 5 tracks of an artist

    ```javascript
    deezer.get("artist",{method:"top",id: "27"})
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
			<tr><td style="padding-left: 8px">id</td><td>The track's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">readable</td><td>true if the track is readable in the player for the current user</td><td>boolean</td></tr><tr><td style="padding-left: 8px">title</td><td>The track's fulltitle</td><td>string</td></tr><tr><td style="padding-left: 8px">title_short</td><td>The track's short title</td><td>string</td></tr><tr><td style="padding-left: 8px">title_version</td><td>The track version</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the track on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">duration</td><td>The track's duration in seconds</td><td>int</td></tr><tr><td style="padding-left: 8px">rank</td><td>The track's Deezer rank</td><td>int</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the track contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 8px">preview</td><td>The url of track's preview file. This file contains the first 30 seconds of the track</td><td>url</td></tr><tr><td style="padding-left: 8px">contributors</td><td>Return a list of contributors on the track</td><td>list</td></tr><tr><td style="padding-left: 8px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name</td><td>object</td></tr><tr><td style="padding-left: 8px">album</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/album" title="album" class="general">album</a> object containing : id, title, cover, cover_small, cover_medium, cover_big, cover_xl</td><td>object</td></tr>		</tbody>
	</table>

- ### albums:
    #### <ins>Description</ins>
    Return a list of artist's albums. Represented by an array of Album objects

    ```javascript
    deezer.get("artist",{method:"albums",id: "27"})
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
			<tr><td style="padding-left: 8px">id</td><td>The Deezer album id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The album title</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the album on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">cover</td><td>The url of the album's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_small</td><td>The url of the album's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_medium</td><td>The url of the album's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_big</td><td>The url of the album's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_xl</td><td>The url of the album's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">genre_id</td><td>The album's first genre id (You should use the genre list instead). NB : -1 for not found</td><td>int</td></tr><tr><td style="padding-left: 8px">fans</td><td>The number of album's Fans</td><td>int</td></tr><tr><td style="padding-left: 8px">release_date</td><td>The album's release date</td><td>date</td></tr><tr><td style="padding-left: 8px">record_type</td><td>The record type of the album (EP / ALBUM / etc..)</td><td>string</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the album contains explicit lyrics</td><td>boolean</td></tr>		</tbody>
	</table>

- ### comments:
    #### <ins>Description</ins>
    Return a list of artist's comments. Represented by an array of Comment objects

    ```javascript
    deezer.get("artist",{method:"comments",id: "27"})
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
    Return a list of artist's fans. Represented by an array of User objects

    ```javascript
    deezer.get("artist",{method:"fans",id: "27"})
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

- ### related:
    #### <ins>Description</ins>
    Return a list of related artists. Represented by an array of Artist objects

    ```javascript
    deezer.get("artist",{method:"related",id: "27"})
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
			<tr><td style="padding-left: 8px">id</td><td>The artist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">name</td><td>The artist's name</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the artist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the artist picture. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the artist picture in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the artist picture in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the artist picture in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the artist picture in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">nb_album</td><td>The number of artist's albums</td><td>int</td></tr><tr><td style="padding-left: 8px">nb_fan</td><td>The number of artist's fans</td><td>int</td></tr><tr><td style="padding-left: 8px">radio</td><td>true if the artist has a smartradio</td><td>boolean</td></tr>		</tbody>
	</table>

- ### radio:
    #### <ins>Description</ins>
    Return a list of tracks. Represented by an array of Track object

    ```javascript
    deezer.get("artist",{method:"radio",id: "27"})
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
			<tr><td style="padding-left: 8px">id</td><td>The track's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">readable</td><td>true if the track is readable in the player for the current user</td><td>boolean</td></tr><tr><td style="padding-left: 8px">title</td><td>The track's fulltitle</td><td>string</td></tr><tr><td style="padding-left: 8px">title_short</td><td>The track's short title</td><td>string</td></tr><tr><td style="padding-left: 8px">title_version</td><td>The track version</td><td>string</td></tr><tr><td style="padding-left: 8px">duration</td><td>The track's duration in seconds</td><td>int</td></tr><tr><td style="padding-left: 8px">rank</td><td>The track's Deezer rank</td><td>int</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the track contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 8px">preview</td><td>The url of track's preview file. This file contains the first 30 seconds of the track</td><td>url</td></tr><tr><td style="padding-left: 8px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name, picture, picture_small, picture_medium, picture_big, picture_xl</td><td>object</td></tr><tr><td style="padding-left: 8px">album</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/album" title="album" class="general">album</a> object containing : id, title, cover, cover_small, cover_medium, cover_big, cover_xl</td><td>object</td></tr>		</tbody>
	</table>

- ### playlists:
    #### <ins>Description</ins>
    Return a list of tracks. Represented by an array of Track object

    ```javascript
    deezer.get("artist",{method:"playlists",id: "27"})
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
			<tr><td style="padding-left: 8px">id</td><td>The playlist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The playlist's title</td><td>string</td></tr><tr><td style="padding-left: 8px">public</td><td>If the playlist is public or not</td><td>boolean</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the playlist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the playlist's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the playlist's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the playlist's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the playlist's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the playlist's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">checksum</td><td>The checksum for the track list</td><td>string</td></tr><tr><td style="padding-left: 8px">user</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/user" title="user" class="general">user</a> object containing : id, name</td><td>object</td></tr>		</tbody>
	</table>