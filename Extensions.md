Extensions allow adding more features to PAM.
# Client Extensions
- location
  - The server will mark all files in `lua/pam/client/extensions` to be sent to clients when they join the server.
  - Clients will automatically include all files in `lua/pam/client/extensions`.
- setup
  1. Create a gmod addon that has a lua file in the mentioned.
  2. Within this script you should add a `name` field to the `PAM_EXTENSION` table to give the new extension a name.  
  3. Add more fields to the `PAM_EXTENSION` table to add functionality to your extension.

```lua
-- EXAMPLE
-- the name of the extension
PAM_EXTENSION.name = "example"
-- this extension will be enabled by default
PAM_EXTENSION.enabled = true

-- It will print "extension initialized" when OnInitialize is called on this Extension
function PAM_EXTENSION:OnInitialize()
  print("extension initialized")
end
```


# Server Extensions
All files in `lua/pam/server/extensions` will automatically be included on the server.