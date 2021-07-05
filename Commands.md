# Chat commands

### TL;DR, I want to set my nickname
1. `/chat name <new name>`, eg. `/chat name Notch`
2. `/chat togglename` to show your nickname. 
3. `/chat shownickname` to check out your new nickname

### `/chat`
Prints out the help message, with a short summary for each subcommand.

![/chat command's help message](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_command.png)

### `/chat shownickname`
Shows you what your nickname would look like in the chat. So if I set my name to `sageman_` with the commands `/chat name sageman_` and `/chat togglename`, then `/chat shownickname` will tell me that my nickname in full is `<sageman_>`.

![My name is sageman_](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_shownickname_anonymous.png)

Otherwise if I have not set my name with `/chat name` or I don't have my name toggled on with `/chat togglename`, then it will tell me that my nickname is `<Anonymous>`

![My name is Anonymous](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_shownickname_anonymous.png)

### `/chat showrealusername`
Show your Minecraft account's username. This is kept as a convenience tool.

### `/chat name <new nickname>`
Sets your nickname and then tells you what it would look like in the chat. Examples of usage include `/chat name sageman_`, `/chat name Notch`, `/chat name cutie:3`. **Keep in mind that you have to toggle your name using `/chat togglename` and you cannot have any spaces in your nickname!!!**

![My name is not toggled yet](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_name_command.png)

### `/chat togglename`
Enables or disables your nickname that you set with `/chat name`. An essential step after `/chat name` if you want it to have an instant effect. The reason for this is because we want to make sure that you have the maximum amount of control over your chat presence. It also shows your nickname as it is after you call it.

![togglename ON](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_togglename_on.png)

You can also turn off your nickname with `togglename`

![togglename OFF](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_togglename_off.png)

### `/chat clear`
Clear all of your settings, including your nickname and its visibility status. This is a shortcut so that you don't have to fiddle around with `/chat togglename` and also to reset your nickname to Anonymous.

![Cleared all of your settings](https://github.com/the-sageman/anomine-guide/blob/master/illustrative/chat_clear_command.png)

# News commands

## TL;DR, I want to check out a news article
1. `/news` for index numbers for step 2
2. `/news <index>` with <index> being the desired article that you wish to check out in step 1

### `/news`
Show the index for all of the news articles. Useful if you want to check out a news article. To get the index needed for `/news <index>`, you need to remove the `#` sign from the ID to the left side of the article name. For example, for `#1 - Trial mode ON (by sageman_, 2021-07-01)`, its index would be `1`.

### `/news <index>`
Show one news article in full. The <index> part can be acquired with `/news`.

# Misc commands

## TL;DR
- `/silentkill` to kill yourself

### `/silentkill`
Kill yourself. Unlike `/kill`, `/silentkill` will not announce your real username, but it will still snitch your death position.