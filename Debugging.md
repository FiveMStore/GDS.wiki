Oh no, Guardian Defence System doesn't work! I need help! Well we're here to help you debugging this issue.

## Step 1.
Did you make any changes to the configuration files? If so please try to start Guardian Defence System without changing anything, download Guardian Defence System again and install it. If you didn't make any changes please skip this step.

## Step 2.
Make sure Guardian Defence System is started AFTER `mysql_async` AND `es_extended` in your server.cfg. Like this:
```txt
start es_extended
start mysql_async
start GDS_AntiCheat
```
Please do NOT copy this and paste it directly into your server.cfg

## Step 3.
Make sure you imported the .SQL in your database. You can check this by searching up these tables in your database:

![](https://www.fivemstore.nl/extra_images/GDS_AntiCheat_Tables.png)

## Step 4.
Restart your server, and check if Guardian Defence System starts now. Still, having issues? Please check your console, if your console looks similar to the image below then you made a mistake in one of your configurations, and you DID NOT follow all steps. Please follow **Step 1** correctly! Not having an issue like in the screenshot below, then you can skip this step!

![](https://www.fivemstore.nl/extra_images/GDS_AntiCheat_Error.png)

## Step 5.
If you're getting this kind of errors like in the image below, make sure you're are running on the latest artifact. Please visit https://github.com/FiveMStore/GDS/wiki/Artifacts-Version if you don't know what version you're running.

![](https://www.fivemstore.nl/extra_images/GDS_AntiCheat_Spam_Errors.png)

## Step 6.
Well if you made it to this step, it should work. If it's still not working and you've followed every single step please contact Solution Beast#0001 on Discord.