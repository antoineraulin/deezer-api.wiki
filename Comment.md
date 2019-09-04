### A comment object 

[![INFO](https://img.shields.io/badge/-INFO-blue.svg?style=for-the-badge)](#INFO) [![ACTIONS](https://img.shields.io/badge/-ACTIONS-blue.svg?style=for-the-badge)](#ACTIONS)

#### <ins>INFO</ins>
Retrieve information from a comment

```javascript
deezer.get("comment",{id: "4179157801"}) //will retrieve information from comment #4179157801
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
<tbody><tr><td style="padding-left: 8px">id</td><td>The comment's Deezer id</td><td>int</td></tr><tr><td style="padding-left: 8px">text</td><td>The content of the comment</td><td>string</td></tr><tr><td style="padding-left: 8px">date</td><td>The date the comment was posted</td><td>timestamp</td></tr><tr><td style="padding-left: 8px">object</td><td>Object the comment belongs to, containing: id, type. Type can be "artist", "album" or "playlist"</td><td>object</td></tr><tr><td style="padding-left: 8px">author</td><td><a href="/api/user" title="user" class="general">user</a> object containing : id, name, link, picture, picture_small, picture_medium, picture_big, picture_xl</td><td>object</td></tr>		</tbody></table>


#### <ins>ACTIONS</ins>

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
					<td><code>deezer.delete("comment",{id:"4179157801"});</code></td>
					<td>Remove a comment</td>
										<td></td>
					<td></td>
					<td></td>
				</tr>
							</tbody>
		</table>


### Related actions
##### album / comments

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
<td rowspan="2"><code>deezer.post("album",{method:"comments",id:"album_id",comment:"your comment"});</code></td>
<td rowspan="2">Add a comment to the album</td>
<td>comment<br></td>
<td>The content of the comment<br></td>
<td>string<br></td>
</tr>
<tr>
<td>id<br></td>
<td>The album id<br></td>
<td>int<br></td>
</tr>
</tbody>
</table>

##### artist / comments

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
<td rowspan="2"><code>deezer.post("artist",{method:"comments",id:"artist_id",comment:"your comment"});</code></td>
<td rowspan="2">Add a comment to the artist</td>
<td>comment<br></td>
<td>The content of the comment<br></td>
<td>string<br></td>
</tr>
<tr>
<td>id<br></td>
<td>The artist id<br></td>
<td>int<br></td>
</tr>
</tbody>
</table>

##### playlist / comments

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
<td rowspan="2"><code>deezer.post("playlist",{method:"comments",id:"playlist_id",comment:"your comment"});</code></td>
<td rowspan="2">Add a comment to the playlist</td>
<td>comment<br></td>
<td>The content of the comment<br></td>
<td>string<br></td>
</tr>
<tr>
<td>id<br></td>
<td>The playlist id<br></td>
<td>int<br></td>
</tr>
</tbody>
</table>