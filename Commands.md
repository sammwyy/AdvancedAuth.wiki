## Player Commands

| Command        | Usage                         | Description                     | Permission | Require autentication |
| :------------- | :---------------------------- | :------------------------------ | :--------- | :-: |
| addmemail      | `/addemail <email>`           | `Add an email to your account.` |            | ✔️ |
| autologin      | `/autologin`                  | `Toggle on/off autologin.`      |            | ✔️ |
| changepassword | `/changepassword <old> <new>` | `Change your password.`         |            | ✔️ |
| login          | `/login <password>`           | `Log in in to your account.`    |            | ❌ |
| logout         | `/logout`                     | `Destroy your current session.` |            | ✔️ |
| register       | `/register <password>`        | `Create a new account.`         |            | ❌ |
| unregister     | `/unregister <password>`      | `Delete you account.`           |            | ✔️ |

## Admin Commands

| Command        | Usage                                | Description                           | Permission                          |
| :------------- | :----------------------------------- | :------------------------------------ | :---------------------------------- |
| accounts       | `/aa accounts <player>`              | `Get a list of alt accounts.`         | `advancedauth.admin.accounts`       |
| changepassword | `/aa changepassword <player> <pass>` | `Change password of a player.`        | `advancedauth.admin.changepassword` |
| forcelogin     | `/aa forcelogin <player>`            | `Forces login of a player.`           | `advancedauth.admin.forcelogin`     |

| ip             | `/aa ip <player>`                    | `Get IP and country of a player.`     | `advancedauth.admin.ip`             |
| migrate        | `/aa migrate`                        | `Start the migrate process.`          | `advancedauth.admin.migrate`        |
| reload         | `/aa reload`                         | `Reloads plugin configuration.`       | `advancedauth.admin.reload`         |
| setspawn       | `/aa setspawn`                       | `Set spawn at your current location.` | `advancedauth.admin.setspawn`       |
| unregister     | `/aa unregister <player>`            | `Delete player account.`              | `advancedauth.admin.unregister`     |