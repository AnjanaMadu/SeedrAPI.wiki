## Initialize client
_Initialize the SeedrAPI class. And login to account._

Params
* `email` - Account email
* `password` - Account password

Example
```python
from seedr import SeedrAPI
seedr = SeedrAPI(email="example@example.com", password="1234")
```

***

## `get_drive()`
_Get the some information about the account. Including the space used, space max, and the list of folders._

<details>
<summary><b>Output</b></summary>
<code>{'space_max': 4831838208, 'space_used': 3177533469, 'is_new': False, 'timestamp': '2022-05-04 14:48:13', 'folder_id': 141511733, 'fullname': '', 'type': 'folder', 'name': '', 'parent': -1, 'indexes': [], 'torrents': [{'id': 57065812, 'name': 'The.Bad.Guys.2022.720p.AMZN.WEBRip.800MB.x264-GalaxyRG[TGx]', 'folder': '', 'size': 836043884, 'hash': '2badfb84363d0ddf7d5173bfdb518c66d786ae0c', 'progress': '0', 'progress_url': 'https://nl33.seedr.cc/subnode_actions.php?callback=?&action=torrent_progress&torrent_id=57065812&c=cuxl9Rps-5PrhAv0PXz59w&t=1651676414', 'last_update': '2022-05-04 14:48:13'}], 'folders': [{'id': 215334472, 'name': 'Sonic.the.Hedgehog.2.2022.720p.WEBRip.800MB.x264-GalaxyRG', 'fullname': 'Sonic.the.Hedgehog.2.2022.720p.WEBRip.800MB.x264-GalaxyRG', 'size': 835875154, 'play_audio': False, 'play_video': False, 
'is_shared': False, 'last_update': '2022-05-03 19:20:54'}, {'id': 215428740, 'name': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG', 'fullname': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG', 'size': 1505614431, 'play_audio': False, 'play_video': False, 'is_shared': False, 'last_update': '2022-05-04 14:10:37'}], 'files': []}</code>
</details>

***

## `get_folder()`
_Get the some information about the folder. Including subfolders and files._

**Params**
* `folder_id` - The folder id.

<details>
<summary><b>Output</b></summary>
<code>{'space_max': 4831838208, 'space_used': 3177533469, 'is_new': False, 'timestamp': '2022-05-04 14:10:37', 'folder_id': 215428740, 'fullname': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG', 'type': 'folder', 'name': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG', 'parent': 141511733, 'indexes': [0, 1], 'torrents': [], 'folders': [], 'files': [{'name': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG.mkv', 'size': 1505613713, 'hash': '57ed96689775b41df7a3dbae9f1772c03778621e', 'folder_id': 215428740, 'folder_file_id': 1158265756, 'file_id': 0, 'last_update': '2022-05-04 14:10:37', 'play_audio': False, 'play_video': True, 'video_progress': '100.00'}, {'name': '[TGx]Downloaded from torrentgalaxy.to .txt', 'size': 718, 'hash': 'c8cd2818f1a67a858deb2706ab7a5f7a0127bdc5', 'folder_id': 215428740, 'folder_file_id': 1158265757, 'file_id': 1, 'last_update': '2022-05-04 14:10:37', 'play_audio': False, 'play_video': False, 'video_progress': '-1.00'}]}</code>
</details>

***

## `get_file()`
_Get the some information about the file. Including the file name, file size, file hash, and download link._

**Params**
* `folder_file_id` - The file id.

<details>
<summary><b>Output</b></summary>
<code>{'url': 'https://nw8.seedr.cc/ff_get/1158265756/Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG.mkv?st=qYk4mjcUx2dGb2w_V3byFA&e=1651765734', 'name': 'Sonic.2.2022.1080p.WEBRip.1400MB.DD2.0.x264-GalaxyRG.mkv', 'result': True}</code>
</details>

***

## `add_torrent()`
_Add a torrent to the account._

**Params**
* `torrent` - Direct link to .torrent or magnet uri.

<details>
<summary><b>Output</b></summary>
<code>{'result': True, 'code': 200, 'user_torrent_id': 57065812, 'title': 'The.Bad.Guys.2022.720p.AMZN.WEBRip.800MB.x264-GalaxyRG[TGx]', 'torrent_hash': '2badfb84363d0ddf7d5173bfdb518c66d786ae0c'}</code>
</details>

***

## `delete_folder()`
_Delete a folder from the account._

**Params**
* `folder_id` - The folder id.

***

## `delete_file()`
_Delete a file from the account._

**Params**
* `folder_file_id` - The file id.