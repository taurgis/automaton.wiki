![Screenshot 1](https://raw.githubusercontent.com/taurgis/automaton/main/screenshot-1.png) ![Screenshot 2](https://raw.githubusercontent.com/taurgis/automaton/main/screenshot-2.png)

# AutoMaton
Hi, and thank you for choosing to use AutoMaton!
Thomas Theunen & Josep Mari Costa started a side project after figuring out how to get logged in quickly using Account Manager with Multi-Factor authentication, keeping security in mind.

# How to get started

## Youtube Instructional Video
[![](https://raw.githubusercontent.com/taurgis/automaton/main/yt.jpeg)](https://www.youtube.com/watch?v=7FG7BQNzDqQ)

## IMPORTANT NOTICE
Ensure that you have a backup One-Time Password Authenticator app like Google Authenticator set up somewhere to ensure you have access to Account Manager anywhere you need it.

AutoMaton will only work in the browser that you have installed the extension in. If you accidentally remove AutoMaton from your browser, you will need to contact your Account Manager to remove the 2FA option from your account to get access to your account again.

## Step I: Make sure you can use "One-Time Password Generators."

To get started with AutoMaton, you will need to activate the "One-Time Password Generator" when adding a Two-Factor authentication option to your account.

![](https://raw.githubusercontent.com/taurgis/automaton/main/add-authenticator.png) 
![](https://raw.githubusercontent.com/taurgis/automaton/main/otp.png)

If you do not have this option available to you, you will have to ask your Organization Admin to activate this option. You can do this in the Account Manager by going to:

`"Organization" > "Your Organization Name" > "MFA Verification Method Settings".`

![Enable TOTP Authenticator Apps](https://raw.githubusercontent.com/taurgis/automaton/main/enable-totp.png)

You can also find more information [on the documentation site](https://documentation.b2c.commercecloud.salesforce.com/DOC1/topic/com.demandware.dochelp/content/b2c_commerce/topics/account_manager/b2c_account_manager_edit_organization.html?resultof=%22%54%4f%54%50%22%20%22%74%6f%74%70%22%20), more specifically step 7.

## Step II: Add the One-Time Password Generator Option to your personal Account Manager Account
Now that the option to use One-Time Password Generators has been added to your Organization, you can now add AutoMaton to be a TOTP application to log in to your account.

### Start to add a One-Time Password Generator (AutoMaton)
Log in to your Account Manager account at https://account.demandware.com/ and click on the "Add" button next to the "Multi-Factor Verification" title on the main page.

Select "One-Time Password Generator" here.

![](https://raw.githubusercontent.com/taurgis/automaton/main/otp.png)

These steps are also on the [documentation site](https://documentation.b2c.commercecloud.salesforce.com/DOC1/topic/com.demandware.dochelp/content/b2c_commerce/topics/account_manager/b2c_account_manager_verify_identity_with_totp_auth_app.html).

### Set up AutoMaton

Now it is time to fire up AutoMaton, click the icon in your browser, and select your private encryption password (AutoMaton will use this to store your Account Manager data securely in the Chrome Synchronised Storage. Once that is done, select an automatic log-out time (shorter is better for security) and click "Unlock."

On the next screen, fill in your Account Manager login and password. After that is done, we need to set up our TOTP Secret (Time-based one-time password).

On the Account Manager page (after you clicked the "One-Time Password Authenticator," you should see a QR-Code. Unfortunately, our plugin can not read QR codes as of yet. So you have to click the link "I Can't Scan the QR Code" at the bottom of the page.

![](https://github.com/taurgis/automaton/blob/main/cant-scan.png?raw=true)

Now you should get a page that looks a little bit like this:

![](https://github.com/taurgis/automaton/blob/main/secret-key.png?raw=true)

Copy past the "Key" field into the TOTP Secret field in AutoMaton. 

### Verify the application
Now that the secret key is pasted into AutoMaton, it can now generate Time-Based One-Time passwords. We need to take the final step to make sure that AutoMaton is generating the correct One-Time passwords. Click the "Copy one-time password to clipboard" link below the "TOTP Secret" field, and paste that into the "Verification Code" field in Account Manager.

Give the authenticator app a name of your choosing (or leave the default name as it is) and submit the form.

### DONE!
Everything should be set up, ready to go now!
