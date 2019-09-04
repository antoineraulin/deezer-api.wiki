### Charts of a specified genre 

[![INFO](https://img.shields.io/badge/-INFO-blue.svg?style=for-the-badge)](#INFO)  [![CHART METHODS](https://img.shields.io/badge/-CHART%20METHODS-blue.svg?style=for-the-badge)](#chart-methods)

#### <ins>INFO</ins>
Retrieve information from a chart

```javascript
deezer.get("chart")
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
<tbody><tr><td style="padding-left: 8px"><b>tracks</b></td><td>list of <a href="https://github.com/antoineraulin/deezer-api/wiki/track" title="track" class="">track</a></td><td>list</td></tr><tr><td style="padding-left: 23px">id</td><td>The track's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 23px">title</td><td>The track's fulltitle</td><td>string</td></tr><tr><td style="padding-left: 23px">title_short</td><td>The track's short title</td><td>string</td></tr><tr><td style="padding-left: 23px">title_version</td><td>The track version</td><td>string</td></tr><tr><td style="padding-left: 23px">link</td><td>The url of the track on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">duration</td><td>The track's duration in seconds</td><td>int</td></tr><tr><td style="padding-left: 23px">rank</td><td>The track's Deezer rank</td><td>int</td></tr><tr><td style="padding-left: 23px">explicit_lyrics</td><td>Whether the track contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 23px">preview</td><td>The url of track's preview file. This file contains the first 30 seconds of the track</td><td>url</td></tr><tr><td style="padding-left: 23px">position</td><td>The position of the track in the charts</td><td>int</td></tr><tr><td style="padding-left: 23px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl, radio</td><td>object</td></tr><tr><td style="padding-left: 23px">album</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/album" title="album" class="general">album</a> object containing : id, title, cover, cover_small, cover_medium, cover_big, cover_xl</td><td>object</td></tr><tr><td style="padding-left: 8px"><b>albums</b></td><td>list of <a href="https://github.com/antoineraulin/deezer-api/wiki/album" title="album" class="">album</a></td><td>list</td></tr><tr><td style="padding-left: 23px">id</td><td>The Deezer album id</td><td>int</td></tr><tr><td style="padding-left: 23px">title</td><td>The album title</td><td>string</td></tr><tr><td style="padding-left: 23px">link</td><td>The url of the album on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">cover</td><td>The url of the album's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 23px">cover_small</td><td>The url of the album's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 23px">cover_medium</td><td>The url of the album's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 23px">cover_big</td><td>The url of the album's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 23px">cover_xl</td><td>The url of the album's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 23px">record_type</td><td>The record type of the album (EP / ALBUM / etc..)</td><td>string</td></tr><tr><td style="padding-left: 23px">explicit_lyrics</td><td>Whether the album contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 23px">position</td><td>The position of the album in the charts</td><td>int</td></tr><tr><td style="padding-left: 23px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl, radio</td><td>object</td></tr><tr><td style="padding-left: 8px"><b>artists</b></td><td>list of <a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="">artist</a></td><td>list</td></tr><tr><td style="padding-left: 23px">id</td><td>The artist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 23px">name</td><td>The artist's name</td><td>string</td></tr><tr><td style="padding-left: 23px">link</td><td>The url of the artist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">picture</td><td>The url of the artist picture. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_small</td><td>The url of the artist picture in size small.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_medium</td><td>The url of the artist picture in size medium.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_big</td><td>The url of the artist picture in size big.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_xl</td><td>The url of the artist picture in size xl.</td><td>url</td></tr><tr><td style="padding-left: 23px">radio</td><td>true if the artist has a smartradio</td><td>boolean</td></tr><tr><td style="padding-left: 23px">position</td><td>The position of the artist in the charts</td><td>int</td></tr><tr><td style="padding-left: 8px"><b>playlists</b></td><td>list of <a href="https://github.com/antoineraulin/deezer-api/wiki/playlist" title="playlist" class="">playlist</a></td><td>list</td></tr><tr><td style="padding-left: 23px">id</td><td>The playlist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 23px">title</td><td>The playlist's title</td><td>string</td></tr><tr><td style="padding-left: 23px">public</td><td>If the playlist is public or not</td><td>boolean</td></tr><tr><td style="padding-left: 23px">link</td><td>The url of the playlist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">picture</td><td>The url of the playlist's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_small</td><td>The url of the playlist's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_medium</td><td>The url of the playlist's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_big</td><td>The url of the playlist's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_xl</td><td>The url of the playlist's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 23px">position</td><td>The position of the playlist in the charts</td><td>int</td></tr><tr><td style="padding-left: 23px">user</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/user" title="user" class="general">user</a> object containing : id, name</td><td>object</td></tr><tr><td style="padding-left: 8px"><b>podcasts</b></td><td>list of <a href="https://github.com/antoineraulin/deezer-api/wiki/podcast" title="podcast" class="">podcast</a></td><td>list</td></tr><tr><td style="padding-left: 23px">id</td><td>The podcast's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 23px">title</td><td>The podcast's title</td><td>string</td></tr><tr><td style="padding-left: 23px">description</td><td>The podcast's description</td><td>string</td></tr><tr><td style="padding-left: 23px">available</td><td>If the podcast is available or not</td><td>boolean</td></tr><tr><td style="padding-left: 23px">rating</td><td>The playlist's rate</td><td>int</td></tr><tr><td style="padding-left: 23px">fans</td><td>The number of playlist's fans</td><td>int</td></tr><tr><td style="padding-left: 23px">link</td><td>The url of the podcast on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">share</td><td>The share link of the podcast on Deezer</td><td>url</td></tr><tr><td style="padding-left: 23px">picture</td><td>The url of the podcast's cover.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_small</td><td>The url of the podcast's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_medium</td><td>The url of the podcast's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_big</td><td>The url of the podcast's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 23px">picture_xl</td><td>The url of the podcast's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 23px">position</td><td>The position of the podcasts in the charts</td><td>int</td></tr>		</tbody></table>



#### <ins>CHART METHODS</ins>
- ### tracks:
    #### <ins>Description</ins>
    Returns the Top tracks.

    ```javascript
    deezer.get("chart",{method:"tracks"})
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
			<tr><td style="padding-left: 8px">id</td><td>The track's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The track's fulltitle</td><td>string</td></tr><tr><td style="padding-left: 8px">title_short</td><td>The track's short title</td><td>string</td></tr><tr><td style="padding-left: 8px">title_version</td><td>The track version</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the track on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">duration</td><td>The track's duration in seconds</td><td>int</td></tr><tr><td style="padding-left: 8px">rank</td><td>The track's Deezer rank</td><td>int</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the track contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 8px">preview</td><td>The url of track's preview file. This file contains the first 30 seconds of the track</td><td>url</td></tr><tr><td style="padding-left: 8px">position</td><td>The position of the track in the charts</td><td>int</td></tr><tr><td style="padding-left: 8px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl, radio</td><td>object</td></tr><tr><td style="padding-left: 8px">album</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/album" title="album" class="general">album</a> object containing : id, title, cover, cover_small, cover_medium, cover_big, cover_xl</td><td>object</td></tr>		</tbody>
	</table>

- ### albums:
    #### <ins>Description</ins>
    Returns the Top albums.

    ```javascript
    deezer.get("chart",{method:"albums"})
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
			<tr><td style="padding-left: 8px">id</td><td>The Deezer album id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The album title</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the album on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">cover</td><td>The url of the album's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_small</td><td>The url of the album's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_medium</td><td>The url of the album's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_big</td><td>The url of the album's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">cover_xl</td><td>The url of the album's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">record_type</td><td>The record type of the album (EP / ALBUM / etc..)</td><td>string</td></tr><tr><td style="padding-left: 8px">explicit_lyrics</td><td>Whether the album contains explicit lyrics</td><td>boolean</td></tr><tr><td style="padding-left: 8px">position</td><td>The position of the album in the charts</td><td>int</td></tr><tr><td style="padding-left: 8px">artist</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/artist" title="artist" class="general">artist</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl, radio</td><td>object</td></tr>		</tbody>
	</table>

- ### artists:
    #### <ins>Description</ins>
    Returns the Top artists.

    ```javascript
    deezer.get("chart",{method:"artists"})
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
			<tr><td style="padding-left: 8px">id</td><td>The artist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">name</td><td>The artist's name</td><td>string</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the artist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the artist picture. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the artist picture in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the artist picture in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the artist picture in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the artist picture in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">radio</td><td>true if the artist has a smartradio</td><td>boolean</td></tr><tr><td style="padding-left: 8px">position</td><td>The position of the artist in the charts</td><td>int</td></tr>		</tbody>
	</table>

- ### playlists:
    #### <ins>Description</ins>
    Returns the Top playlists.

    ```javascript
    deezer.get("chart",{method:"playlists"})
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
			<tr><td style="padding-left: 8px">id</td><td>The playlist's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The playlist's title</td><td>string</td></tr><tr><td style="padding-left: 8px">public</td><td>If the playlist is public or not</td><td>boolean</td></tr><tr><td style="padding-left: 8px">nb_tracks</td><td>Nb tracks in the playlist</td><td>int</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the playlist on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the playlist's cover. Add 'size' parameter to the url to change size. Can be 'small', 'medium', 'big', 'xl'</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the playlist's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the playlist's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the playlist's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the playlist's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">checksum</td><td>The checksum for the track list</td><td>string</td></tr><tr><td style="padding-left: 8px">position</td><td>The position of the playlist in the charts</td><td>int</td></tr><tr><td style="padding-left: 8px">user</td><td><a href="https://github.com/antoineraulin/deezer-api/wiki/user" title="user" class="general">user</a> object containing : id, name</td><td>object</td></tr>		</tbody>
	</table>

- ### podcasts:
    #### <ins>Description</ins>
    Returns the Top podcasts.

    ```javascript
    deezer.get("chart",{method:"podcasts"})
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
			<tr><td style="padding-left: 8px">id</td><td>The podcast's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">title</td><td>The podcast's title</td><td>string</td></tr><tr><td style="padding-left: 8px">description</td><td>The podcast's description</td><td>string</td></tr><tr><td style="padding-left: 8px">available</td><td>If the podcast is available or not</td><td>boolean</td></tr><tr><td style="padding-left: 8px">rating</td><td>The playlist's rate</td><td>int</td></tr><tr><td style="padding-left: 8px">fans</td><td>The number of playlist's fans</td><td>int</td></tr><tr><td style="padding-left: 8px">link</td><td>The url of the podcast on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">share</td><td>The share link of the podcast on Deezer</td><td>url</td></tr><tr><td style="padding-left: 8px">picture</td><td>The url of the podcast's cover.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_small</td><td>The url of the podcast's cover in size small.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_medium</td><td>The url of the podcast's cover in size medium.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_big</td><td>The url of the podcast's cover in size big.</td><td>url</td></tr><tr><td style="padding-left: 8px">picture_xl</td><td>The url of the podcast's cover in size xl.</td><td>url</td></tr><tr><td style="padding-left: 8px">position</td><td>The position of the podacst in the charts</td><td>int</td></tr>		</tbody>
	</table>