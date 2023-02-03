# Classes

## DBLClient

### arguments
- `bot`: (interactions.Client) An instance of a discord-py-interactions Client object

### kwargs
- `auth`: (dict) List URL as key and the Token as the value
- `interval`: [Default: `1800`] (int) interval in seconds between each auto posting of guild count
- `auto_post`: [Default: `True`] (bool) Set auto posting

### Methods
- `add_auth`: Sets an authorisation token for the given list URL from botblock.org
  - `list_url`: (str) The URL of the list from botblock.org (without https:// or http://)
  - `auth_token`: (str) The authorisation token this list provided you to use their API
- `remove_auth`: Removes an authorisation token for the given list URL from botblock.org
  - `list_url`: (str) The URL of the list from botblock.org (without https:// or http://)
- `post_count`: POST current server/guild count based on bot data

# Exception Classes

- EmptyResponse
- RateLimited
- RequestFailure