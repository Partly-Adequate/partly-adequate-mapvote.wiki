Extensions allow adding more features to PAM.

- setup
  1. Create a gmod addon that has a lua file in `lua/pam/client/extensions` or `lua/pam/server/extensions` depending on what kind of extension you want to create.
  2. Add functionality by adding fields to the `PAM_EXTENSION` table from within the script.

```lua
-- EXAMPLE
-- the name of the extension
PAM_EXTENSION.name = "example"
-- this extension will be enabled by default
PAM_EXTENSION.enabled = true

-- It will print "extension initialized" when OnInitialize is called on this extension
function PAM_EXTENSION:OnInitialize()
  print("extension initialized")
end
```

# Client Extensions
- The server will mark all files in `lua/pam/client/extensions` to be sent to clients when they join the server.
- Clients will automatically include all files in `lua/pam/client/extensions`.

# Server Extensions
- The server will automatically include all files in `lua/pam/server/extensions`.
