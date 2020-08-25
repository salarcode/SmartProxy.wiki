# How to use GFWList in SmartProxy

**What is GFWList?**

It is a list of rules around websites/urls that are being blocked in China. SmartProxy can use this list to populate the list of rules and bypass them automatically.

For more information on GFWList please head to their repository here: https://github.com/gfwlist/gfwlist

**🔥 How to subscribe to a GFWList**

Please note that this guide is for English version of the extension.

It is done in just a few steps.
* Open Settings page
* Open "Proxy Rules Subscriptions" page.
* Click "Subscribe to a rules list" button.
* Enter "https://raw.githubusercontent.com/gfwlist/gfwlist/master/gfwlist.txt" for URL.
* Make sure "Enabled" is checked.
* Select "Base64" for Obfuscation.
* Select "AutoProxy/GFWList" for Format.
* Click "Test" button. After a few seconds a successful message should appear.
* Click "Save" button. A new record should be displayed in the Grid.
* Click "Save Changes" button.
* Done, the rules are applied now.

**Things to note**

Because this lists thousands of rules, it may slow down your browser and its browsing speed. Please be cautious about this. You can disable the subscriptions and activate them again at any time.