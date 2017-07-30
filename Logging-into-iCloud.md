The plugin preferences window contains the fields where you enter your iCloud email and password.

## Step 1
Enter your iCloud email and password into the first 2 fields. After you have these entered, press the "Login" button to test the iCloud API connection. If you don't have 2 Step Verification enabled on your account, you are done. If otherwise, continue to step 2.

## Step 2
After a successful login, you need to send an sms message with a code to one of your trusted devices. Select a device from the 2FA Device dropdown and then press "Select" to send the code.

## Step 3
Enter the code into the "iCloud 2FA Key" field and press "Go". Press the "Login" button near the top again to make sure everything was successful. If it was, a log message should be displayed saying "Logged into iCloud API!" Apple should remember this device for approximately 2 months, and then you will need to resend a code to one of your trusted devices again.

**Make sure to press save in order for the plugin to login in to iCloud each polling period.**