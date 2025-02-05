## Wiki

This section provides detailed information about the plugin's usage, configuration, and features.

### Placeholders

Use these placeholders in other plugins or broadcasts:

| Placeholder                     | Description                                                                 | Example                     |
|---------------------------------|-----------------------------------------------------------------------------|------------------------------|
| `%leaderboard_name_<type>_<position>%` | Returns the player name at the specified position in the leaderboard.       | `%leaderboard_name_mobkills_1%` |
| `%leaderboard_value_<type>_<position>%` | Returns the value at the specified position in the leaderboard.             | `%leaderboard_value_blocks_3%` |

`<type>` should be replaced with the leaderboard type (e.g., `mobkills`, `blocks`).
`<position>` should be replaced with the desired position (e.g., `1`, `2`, `3`).


### Commands

| Command              | Description                                                                 | Permission Required |
|-----------------------|-----------------------------------------------------------------------------|-----------------------|
| `/leaderboard <type>` | Opens the leaderboard GUI for the specified type.                             | None                   |
| `/leaderboard update <type>` | Updates the specified leaderboard.                                           | `leaderboards.update` |
| `/leaderboard update *` | Updates all leaderboards.                                                    | `leaderboards.update` |
| `/leaderboard reload`  | Reloads the plugin configuration.                                          | `leaderboards.reload`  |


### Permissions

| Permission           | Description                                                                 | Default Value |
|-----------------------|-----------------------------------------------------------------------------|-----------------|
| `leaderboards.update` | Allows updating leaderboards.                                           | `op`             |
| `leaderboards.reload`  | Allows reloading the plugin configuration.                                          | `op`             |


### Usage

1. **Installation:** Download the latest release and place the JAR file in your server's plugins folder.
2. **Configuration:** Configure the leaderboards in the `config.yml` file.
3. **Commands:** Use the commands listed above to view and update leaderboards.
4. **PlaceholderAPI:** Use the PlaceholderAPI placeholders to display leaderboard data in other plugins or broadcasts.


### Further Information

- **Automatic Updates:** Leaderboards are automatically updated every 30 seconds (configurable).
- **Data Persistence:** Leaderboard data is saved persistently to `data.yml`.
- **Pagination:** Leaderboards with more than 45 entries are paginated.
- **GUI Security:** The leaderboard GUI is protected against item manipulation.