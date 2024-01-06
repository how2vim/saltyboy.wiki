There are two primary methods of figuring out what is going wrong with SaltyBoy. First is [Verbose Debugging](#verbose-debugging) which allows users to see what the extension is doing, how it's betting and any other factors that might be in play. As well if you feel like the extension pop-up window is not reflective of what the app is doing you can also [Dump Settings](#dump-settings) which allows users to verify what SaltyBoy has stored in the extension storage.

## Verbose Debugging

1. Open the SaltyBoy pop-up and ensure debugging is enabled under "Debug Information":

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/1e6d63ac-5447-43b3-a649-5784743c1275)

2. Navigate to `chrome://extensions`.

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/6d4fd82d-575b-426c-b5f3-b09173016108)

3. Ensure "Developer mode" is enabled.

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/58af7746-ec2c-426b-ab6f-663bd8c6c3dc)

4. Locate "Salty Boy" extension in the cards and click on the "service worker" link. This should pop-open a Chrome inspector window, leave this window open.

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/09a6fc29-2135-4248-80f0-567515a104e0)

5. Navigate to SaltyBet and the inspector window should now include verbose debug information about what it is doing.

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/2342e78e-5388-4bf0-89bc-b74a0ede4a54)

6. Send screen grabs or copy paste logs for further investigation in a GitHub issue.


## Dump Settings

1. Navigate to "Debug Information" and click on "Alert & Log Local Storage".

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/9ff991b3-1aaa-471b-bc34-27f3e64fdbf4)

2. This should pop open an alert window with all the information stored locally.

![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/79a16fc2-add8-4003-88d5-ef7ee216ea74)

> **Note**: This may not show all available information and some of it may be cut-off with a `...`. When you hit this button if you follow [Verbose Debugging](#verbose-debugging) this should also console log the information. 
> 
> ![image](https://github.com/FranciscoAT/saltyboy/assets/5719634/5ed7ede3-e147-4eef-b5d2-b82a039dbc9d)


