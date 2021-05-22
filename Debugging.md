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