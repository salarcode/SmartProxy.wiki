This guide will help you enable detailed verbose diagnostics information that are useful to devs to tackle the issues and bugs.
First we need to enable diagnostics and then we need to download them.

# Enabling Diagnostics

Open `Settings` page and look for a faded `diag?` word on the bottom left of the page.

![image](https://user-images.githubusercontent.com/1272095/215234006-e51014fc-b7bc-4a90-bb3b-b934ef1a6d3b.png)


Click on that and confirm `Are you sure to enable diagnostics?` message. Then you'll be notified that diagnostics are enabled and a new tab will bring you here (..again? :)

Now the diagnostics are enabled. Please not that diagnostics are enabled for this session and that means by closing browser everything will be back to normal.

## Gather Information
Do the actions that you have asked to or do things that you think are not working properly.


# Download diagnostics
To download you can do either of these.

### Click `diag?`
Simply click on the `diag?` word again and you'll be receive a download containing the logs. The file format should be something like `smartproxy-diagnostics-{time}.json`

![image](https://user-images.githubusercontent.com/1272095/215234020-6ab10804-5596-4902-87cc-0552d86b12f1.png)

You are done and don't need to the next step. 👍 

# Download diagnostics using console (advanced)
Another way of downloading the logs is from debugging console

### Google Chrome

![image](https://user-images.githubusercontent.com/1272095/215233845-1cc45083-f0b7-45ac-b31b-5976f2e52f6f.png)


### Firefox

![image](https://user-images.githubusercontent.com/1272095/215233891-edb7b796-4417-471b-86b3-277b77131998.png)


### In Console
Now that `Console` is open enter command `copy(SmartProxyGetDiagLogs())`. This will copy logs to clipboard, now paste the content to a text file in `notepad` and send it over.

![image](https://user-images.githubusercontent.com/1272095/215233965-cc4e125a-f55f-475b-bbcc-ded932512224.png)


# Email the logs.
Please send the logs as instructed via email to the devs.

# WARNING
The diagnostics information most likely will contain sensitive information like the pages you've visited (full url only) or the proxy servers you have added to your extension with their username/passwords. DO NOT SHARE THE LOGS in public.
