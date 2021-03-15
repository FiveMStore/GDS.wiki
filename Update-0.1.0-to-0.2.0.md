# Update 0.1.0+ to 0.2.0
Please follow this tutorial carefully, one wrong step and you might lose your settings.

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