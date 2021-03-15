# Update 0.1.0+ to 0.2.0
Please follow this tutorial carefully, one wrong step and you might lose your settings. Need help? We are happy to help you updating your files, feel free to contact **Solution Beast#0001** or **Lotuskoekje™#2198** on Discord, or sent us an email at [info@fivemstore.nl](mailto:info@fivemstore.nl) containing all your GDS files.

## Step 1.
Copy and paste the file ```config_esx.lua``` from the update to the old directory.

## Step 2.
Copy and paste the file ```__resource.lua``` from the update to the old directory. You MUST replace this file.

## Step 3.
Copy and paste the ```client``` and ```server``` folder from the update to the old directory. You MUST replace these folders.

## Step 4.
Remove this on line 32 in the old ```config.lua```.
```lua
Config.DiscordWebhook = 'YOUR WEBHOOK HERE'
```

Add these lines to the line that you just deleted. You're more replacing it but I want to be as clear as possible.
```lua
Config.DiscordWebhooks = {
	BanNotices = 'YOUR WEBHOOK HERE',
	Reports = 'YOUR WEBHOOK HERE',
	WeaponReceipt = 'YOUR WEBHOOK HERE',
	UpdateReminder = 'YOUR WEBHOOK HERE'
}
```

## Step 5.
Add these somewhere in the old ```config.lua```. Should be located underneath the ```Config.DiscordWebhooks```.
```lua
Config.UpdateReminder = true -- This will send an embedded message to the "UpdateReminder" webhook when there's a new version available. NOTE: There will be always a console print if there's a new version out.

Config.ReportSystem = true
```

## Step 6.
Remove these lines in the old ```config.lua```.
```lua
Config.ESX = {
	Enabled = false, -- Enable this if you're using ESX.
	Mode = 'DEFAULT' -- Do not change this.
}

Config.AntiWeaponSpawn = { -- [STABLE] [ESX ONLY] This sends a message to discord if someone is using a weapon that has not been bought but spawned in.
	Enabled = false,
	Webhook = 'YOUR WEBHOOK HERE' -- Add a custom discord webhook here if you would like to separate the messages.
}
```

## Step 7.
You're all set! There's no need to replace anything, you don't have to import the SQL.sql since there's no update yet.