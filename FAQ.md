# What is AutoMaton?

AutoMaton is a side project developed by Thomas Theunen & Josep Mari Costa to make life a little easier for people to log into Account Manager a few times per hour.

Clients who do not want to install Salesforce Authenticator on their personal devices can benefit from this solution.
With this option, you can still securely log into Account Manager on your work device.

# How do I set up AutoMaton?
To answer your question, we have made a youtube demo video here: https://www.youtube.com/watch?v=7FG7BQNzDqQ.

# Is AutoMaton secure?
Yes, it is. You have to enter an encryption password which is only valid for the amount of time you configure. This password encrypts your Account Manager account data in the Chrome Synchronised Storage. We store the data using AES encryption.

So even if someone can access your Synchronised Storage, all they would find is an encrypted version of your data that they will not be able to access without knowing your password.

**_Note_**: Please choose a secure password, '1234' might not be a good idea ;-)

**_Note_**: Although we have provided the option to remain logged in in the extension until the browser closes, this is not the most secure option!

# Does AutoMaton work with Salesforce Authenticator right now?
No, it does not. Currently, only TOTP authentication is supported. Therefore, we act like other applications such as Google Authenticator or 1password.
For Automaton to work, do not configure the Salesforce Authenticator option (for now).

Since we are unable to change the order of the Multi-Factor Authentication options, only make use of TOTP solutions for AutoMaton to work.

![One-Time Password](https://raw.githubusercontent.com/taurgis/automaton/main/otp.png)

# But what if I still want to make use of the Salesforce Authenticator app?
Then AutoMaton is not the plugin for you (at the moment).

# Something is wrong. It does not work for me?
Then you can contact us at [thomas.theunen@forward.eu](mailto:thomas.theunen@forward.eu), and we'll have a look at what the issue is.

# Can I use the extension in staging and production?
Yes. However, we recommend setting the automatic logout to 15 minutes when doing so.