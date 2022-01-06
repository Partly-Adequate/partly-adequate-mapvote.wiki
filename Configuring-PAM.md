# Main Configuration
PAM uses [pacoman](https://github.com/Partly-Adequate/partly-adequate-configuration-manager).

## Server
### PAM settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam | vote_length | The length of a map vote| integer | 30|

### Map Provider settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/map_provider | enabled | enables/disables the map provider | boolean | true |
pam/map_provider | prefixes | Maps are only selected when at least one prefix fits. | string | "" | When set to "", this criterion is ignored.
pam/map_provider | blacklist | Maps on this list won't ever be selected. | string | "" |
pam/map_provider | whitelist | Maps on this list can be selected even when the prefixes don't fit. | string | "" | 
pam/map_provider | limit | The amount of maps that will be selected. | integer | 20 | When set to 0, all maps that fit the other criteria are selected.
pam/map_provider | cooldown | The amount of mapchanges it takes until a map is selectable again | integer | 3 | When set to 0, the cooldown is disabled.

### Lottery Voting settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/lottery_voting | enabled | enables/disables lottery voting | boolean | true | Make sure to disable any other vote type

### Plurality Voting settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/plurality_voting | enabled | enables/disables plurality voting | boolean | true | Make sure to disable any other vote type

### Terrortown Support settings
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/terrortown_support | enabled | enables/disables terrortown support (requires a map change to take effect) | boolean | true |

## Client
### Map Icons
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/map_icons | enabled | enables/disables the default map icon provider | boolean | true |

### Special Icons
Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
pam/special_icons | enabled | enables/disables the default special icon provider | boolean | true |
