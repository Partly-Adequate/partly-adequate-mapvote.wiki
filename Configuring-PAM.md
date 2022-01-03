# Main Configuration
PAM uses pacoman.

## Server
### PAM settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
server_settings/pam | vote_length | The length of a map vote| integer | 30|

### Map Provider settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
server_settings/pam/map_provider | enabled | enables/disables the map provider | boolean | true |
server_settings/pam/map_provider | prefixes | Maps are only selected when at least one prefix fits. | string | "" | When set to "" this criterion is ignored.
server_settings/pam/map_provider | blacklist | Maps on this list won't ever be selected. | string | "" |
server_settings/pam/map_provider | whitelist | Maps on this list can be selected even when the prefixes don't fit. | string | "" | 
server_settings/pam/map_provider | limit | The amount of maps that will be selected. | integer | 20 | When set to "" this criterion is ignored.
server_settings/pam/map_provider | cooldown | The amount of mapchanges it takes until a map is selectable again | integer | 3 | Set this to 0 to disable the cooldown

### Lottery Voting settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
server_settings/pam/lottery_voting | enabled | enables/disables lottery voting | boolean | true |

### Terrortown Support settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
server_settings/pam/terrortown_support | enabled | enables/disables terrortown support (requires a map change to take effect) | boolean | true |

## Client
### Map Icons
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
client_settings/pam/map_icons | enabled | enables/disables the default map icon provider | boolean | true |

### Special Icons
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
client_settings/pam/special_icons | enabled | enables/disables the default special icon provider | boolean | true |
