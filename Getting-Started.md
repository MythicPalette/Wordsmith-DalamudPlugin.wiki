# UI Overview
<img width="523" height="441" alt="image" src="https://github.com/user-attachments/assets/9d216493-df19-4374-a3b7-9a1c91bd81f9" />


1. Channel Parse Lock
2. Channel Options
3. OOC Toggle
4. Text Preview Area
5. Text Input Area
6. Previous Chunk Button
7. Copy Chunk Button
8. Next Chunk Button
9. Clear Text Button
10. Delete Pad Button

# Commands
`/scratchpad` This opens a new Scratch Pad

`/scratchpad <id>` This re-opens a Scratch Pad with the given Id or creates it. This includes text Ids so you can even do things like `/scratchpad Phantom RP` to create a Scratch Pad with the id "Phantom RP" as seen below. This is great for managing multiple Scratch Pads.

<img width="408" height="205" alt="image" src="https://github.com/user-attachments/assets/fef5250f-94cc-48f5-9f40-d6ce49f9520c" />

`/wordsmith` Opens the settings window.

`/thesaurus` Opens the thesaurus window.


# Using The Text Editor
To start using Wordsmith, use the `/scratchpad` command. This will open a new Scratch Pad. You can have as many Scratch Pads open as you want. 

Type your text in the `Text Input Area`. When you are finished writing your text, press the `Copy Chunk Button`. This will copy the fully formatted text to your clipboard. You can then paste this text into the game's textbox and hit enter. If you use the enter key to add a new line to the `Text Input Area`, this will manually define the end of a chunk. This is great for manually breaking apart your text for the flow of RP but can be used however you like.

If you type a channel into the `Text Input Area` and `Channel Parse Lock` is `Unlocked`, you change the channel by typing it into the `Text Input Area` followed by a space at the very start of the text. (i.e. Typing `/fc` followed a space will change the current channel to `Free Company`. If the `Channel Parse Lock` is locked, this behavior is disabled.

If your text is too long for a single message, the text will automatically be broken up into `Chunks` that will fit in the text. If your message is broken into chunks, click the `Copy Chunk Button`, paste and send the text, then click the `Copy Chunk Button` again. The `Copy Chunk Button` automatically goes to the next chunk, there is no need to use the `Next Chunk Button` every time.

Once you've sent all chunks, you can press the `Clear Text Button`. This will remove all of the text and give you a clean Scratch Pad. There is an option in Settings that, when enabled, automatically clears the text for you upon copying the last `Chunk`.

# Chunk Controls
The `Previous Chunk Button` and `Next Chunk Button` are useful for copying chunks out of order or — as is more often the case — to re-copy a chunk if you accidentally double-click the button.

# Aliases
Aliases are a more advanced feature designed to save time. They allow you to create custom slash commands for changing channels. The most practical use of this is if you have someone you frequently `/tell` with, you can create an alias which allows you to automatically switch the Scratch Pad to `/tell` with that user's info already entered as demonstrated below.
![ffxiv_dx11_1iCRHepbFi](https://github.com/user-attachments/assets/f17f2a00-c61b-403f-b437-c04d1bf55a85)

# Scratch Pad History
By selecting `History` in the `Text` menu on a Scratch Pad, you can see the chunk history.
<img width="387" height="393" alt="image" src="https://github.com/user-attachments/assets/1f2766b1-61f7-449f-acf7-c4ad9ff61045" />


This history allows you to view the log of the chat but it also allows you to interact with this data. Using the context menu — accessed via right-click — you will be presented with the following options:

`Reload Pad State` This reloads the pad with that data, restoring your text and chunk data.

`Copy All To Clipboard` Copy the entire text to clipboard.

`Copy Text To Clipboard` There is one key difference between this and the previous option; this one copies only the right-clicked chunk.

`Delete` deletes this item from history

`Delete All` empties your history.

# Word Usage
By selecting `Word Usage` from the `Text` menu, you can access your word usage stats. If you worry that you use a word too frequently or just want to know what a breakdown of your word usage looks like, you can here.

You can also sort the list by clicking on either the `Word` or `Uses` header.