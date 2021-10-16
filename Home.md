Welcome to the chat wiki!

---

When you start the app, you will be welcome by a message : 
```
============================
Welcome on this chat, please use the command /nick to set a nickName . Or use /help to show the help
============================
```

When the client show you this message, you are correctly connected to the server, and you just need to use the "[nick](https://github.com/thib3113/chat/wiki/Commands#nick-)" command, to select a nickName, and start to chat . 

## Chatting
To chat, you just need to write your text on the console, and press enter . 
You will show an history of what you write, and an example of what the other people saw .

For example :
 
![screenshot of the chat](https://github.com/thib3113/chat/blob/main/.github/documentation/captures/screenshot_chat1.png?raw=true)

Here is a detail : 
```
============================
Welcome on this chat, please use the command /nick to set a nickName . Or use /help to show the help       <<< this is the welcome message
============================
/nick toto                                                                                                 <<< I'm setting my nickName
system : Hello @toto                                                                                       <<< The server confirm my new nickName
system : @thib just connected                                                                              <<< Oh it seems I'm not alone, thib just connected
hello                                                                                                      <<< I write "hello", here is my history
toto : hello                                                                                               <<< Here is my message, with my nickName
thib : hello @toto                                                                                         <<< thib answer me with an hello
█                                                                                                          <<< my cursor is blinking, telling me I can write a message
```

Here, we have two clients, `toto` and `thib` : 
  - I'm `toto` (I set my nickName using `/nick`)
  - I can see `thib` connect just after me
  - so I send `hello`
  - and it answer by `hello @toto` .

On the screen, you can see that : 
 - the server speak as `system` in red color
 - thib and toto get a random color, to difference them (colors are really limited, so some people can get same color / color can be the same has your default console color)
 - if someone write @toto it's writen in bold for me (because it's my nickName), but it's not in bold for other users

Here is the point of view for `thib` : 


![screenshot of the chat](https://github.com/thib3113/chat/blob/main/.github/documentation/captures/screenshot_chat2.png?raw=true)


You can use only printable ASCII characters : aka from ` `(space)  to `~`(tilde) - [read more](https://www.asciitable.com/)