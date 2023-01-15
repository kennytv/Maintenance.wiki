## Overarching admin permission
If a player has the `maintenance.admin` permission, they will have access to all Maintenance related commands and actions, so you won't have to distribute each permission individually.

This permission is also required to receive update notifications.

## Command permissions
The `maintenance.command` permission is required to use the `/maintenance` command in general.

To get a full list of command permission, see [**here**](https://github.com/kennytv/Maintenance/wiki/Commands).

## Other permissions
* `maintenance.bypass` to be able to join the server during maintenance
* `maintenance.joinnotification` to receive a notification when someone tries to join the server during maintenance

On Bungee/Velocity:
* `maintenance.singleserver.bypass.<server>` to be able to join the proxied server during maintenance (whereas `<server>` is the target server name in lowercase letters)
