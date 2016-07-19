###THIS SETTINGS ARE ONLY FOR THE EXTENDED ADMINTOOLS

| Setting | Values | Description |
| ---- |----| -----|
| `KickOnDefaultName` | True/False | Kicks every player if their name starts with "RLD!", "Player" or "nosTEAM". |
| `KickOnNameDifference` | True/False | Kicks every player which's nickname is not the same as his Socialclub name. |
| `SocialClubOnly` | True/False | Kicks every player if their social club name is "RLD!", "Player" or "nosTEAM".  |
| `MOTD` | Any Text | A custom welcommessage which will be send to new players through the chat. |
| `MaxPing` | Number | If players exceed these ping limit, they'll get kicked. |
| `AntiClones` | True/False | If a "Player (1)" connects, "Player" will get kicked. (Only use this on private servers) |
| `KickOnOutdatedScript` | True/False | Checks if the player's script version matches `ScriptVersion`. |
| `KickOnOutdatedGame` | True/False | Checks if the player's game version matches `KickOnOutdatedGame`.  |
| `ScriptVersion` | Any Text | Use /info on yourself to get your version. |
| `GameVersion` | Any Text | Use /info on yourself to get your version. |
| `ColoredNicknames` | True/False | Should player be allowed to have colored nicknames? |
| `ServerName` |  | Re-Enter the server name here cause somehow i can't access it through AdminTools |
| `OnlyAsciiNickName` | True/False | Kicks players with non-ASCII chars in their nickname. |
| `OnlyAsciiUserName` | True/False | Kicks players with non-ASCII chars in their username. |
| `LimitNickNames` | True/False | Limit nicknames to 3-33 chars. |

##Example Content:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <configSections>
        <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
            <section name="AdminTools.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" allowExeDefinition="MachineToLocalUser" requirePermission="false" />
        </sectionGroup>
    </configSections>
    <userSettings>
        <AdminTools.Properties.Settings>
            <setting name="KickOnDefaultName" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="KickOnNameDifference" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="SocialClubOnly" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="MOTD" serializeAs="String">
                <value>Welcome to this GTA 5 Co-op Server! Max Ping: 250</value>
            </setting>
            <setting name="MaxPing" serializeAs="String">
                <value>250</value>
            </setting>
            <setting name="AntiClones" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="KickOnOutdatedScript" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="KickOnOutdatedGame" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="ScriptVersion" serializeAs="String">
                <value>VERSION_0_9</value>
            </setting>
            <setting name="GameVersion" serializeAs="String">
                <value>26</value>
            </setting>
            <setting name="ColoredNicknames" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="ServerName" serializeAs="String">
                <value>GTA Coop Server</value>
            </setting>
            <setting name="OnlyAsciiNickName" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="OnlyAsciiUserName" serializeAs="String">
                <value>False</value>
            </setting>
            <setting name="LimitNickNames" serializeAs="String">
                <value>True</value>
            </setting>
        </AdminTools.Properties.Settings>
    </userSettings>
</configuration>
```