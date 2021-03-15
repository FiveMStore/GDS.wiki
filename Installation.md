# Welcome to the installation page of Guardian Defence System.
Today you will learn how to install GDS. It's very simple but you must follow the right steps to let it work properly.

## Required Installation
### Step 1.
Import the SQL.sql into your database by dropping it in PHPMyAdmin. Make sure the import goes right.

### Step 2.
Add your staff to the whitelist so that they will not get banned.

**Example:**
```lua
Config.whitelist = {
	'steam:11000010f0942fc',
	'license:60234addff51567acce68ccb05c276ef56995a72',
	'live:844428368859121',
	'xbl:2535431581016709',
	'discord:317703882371235840'
}
```

### Step 3.
Add the resource to your server.cfg.

**Example:**
```lua
start GDS_AntiCheat
```

### Step 4.
Make sure you've access to GDS and you're good to go! Don't have access? Please contact us on Discord: **Solution Beast#0001** or via email: [info@fivemstore.nl](mailto:info@fivemstore.nl).

<br></br>
<br></br>
## ESX Installation
Are you using ESX? Please follow this tutorial too if you're using ESX.

### Step 1.
Make sure to uncomment these lines. Do you see the ```--```, ```--[[``` and ```]]```? Remove those symbols with your favorite code editor.

**Before:**
```lua
resource_manifest_version "44febabe-d386-4d18-afbe-5e627f4af937"

server_scripts {
	--'@es_extended/locale.lua',
	'server/server.lua',
	'@mysql-async/lib/MySQL.lua',
	'config.lua',
	'config_client.lua',
	'config_esx.lua'
}

client_scripts {
	--'@es_extended/locale.lua',
	'client/client.lua',
	'client/clientextra.lua',
	'config_client.lua',
	'config_esx.lua'
}

--[[
dependencies {
	'es_extended'
}
]]
```
**After:** _DO NOT COPY AND PASTE THIS, THIS WILL NOT WORK ON NEWER VERSIONS._
```lua
resource_manifest_version "44febabe-d386-4d18-afbe-5e627f4af937"

server_scripts {
	'@es_extended/locale.lua',
	'server/server.lua',
	'@mysql-async/lib/MySQL.lua',
	'config.lua',
	'config_client.lua',
	'config_esx.lua'
}

client_scripts {
	'@es_extended/locale.lua',
	'client/client.lua',
	'client/clientextra.lua',
	'config_client.lua',
	'config_esx.lua'
}

dependencies {
	'es_extended'
}
```

### Step 2.
Make sure you enable the ESX setting in ```Config_ESX.lua```

**Example:**
```lua
Config_ESX.ESX = {
	Enabled = true,
	Mode = 'DEFAULT'
}
```

### Step 3. _(Optional)_
Feel free to change the settings in the ESX config to your desired values.