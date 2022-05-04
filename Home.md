# SeedrAPI Wiki
Welcome to SeedrAPI wiki. This space is for community and usage information that either hasn't made into the documentation yet, or doesn't belong there. Feel free to expand on anything you like.

## Documentation
Please go to [Docs](https://github.com/AnjanaMadu/SeedrAPI/wiki/Docs) section

## Usage
```python
# Import the lib
from seedr import SeedrAPI

# Create API client
seedr = SeedrAPI(email="someone@example.com", password="1234")

# Add a torrent
output = seedr.add_torrent("magnet:?xt=urn:btih:xxxxxxxxxxxxxxxx")
print(output)
```

## Support
* Open a [issue](https://github.com/AnjanaMadu/SeedrAPI/issues)
* Contact developer @ [telegram](https://t.me/anjana_ma)