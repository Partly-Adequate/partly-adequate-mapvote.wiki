# Main Configuration
PAM is configured via pacoman.

Path | Setting | Description | Type | Default| Special values
-|-|-|-|-|-
server_settings/pam | vote_length | The length of a map vote| integer | 30|
server_settings/pam/map_provider | prefixes | Only maps where at least one prefix fits are selected | string | "" | When set to "" this criterion is ignored.
server_settings/pam/map_provider | blacklist | Maps on this list won't ever be selected | string | "" |
server_settings/pam/map_provider | whitelist | Maps on this list can be selected even when the prefixes don't fit | string | "" | 
server_settings/pam/map_provider | limit | Only maps where at least one prefix fits are selected | string | "" | When set to "" this criterion is ignored.
server_settings/pam/map_provider | cooldown | Only maps where at least one prefix fits are selected | string | "" | When set to "" this criterion is ignored.