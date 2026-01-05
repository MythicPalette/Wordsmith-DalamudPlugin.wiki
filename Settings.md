# General
`Show Advanced Settings` Shows a few "Advanced" features of Wordsmith.

`Never Show Notices` Hides any and all notices that I may put out for Wordsmith.

`Track Word Usage` This is NOT telemetry. I do not collect this information in any way and I have no access to it. This is entirely a local statistic so that you, as the user, can see what words you use frequently in case you want to work on that.

`Thesaurus History Size` This is the amount of thesaurus searches to keep in history. If you go over this number, the oldest ones are deleted first.

`Move repeated search to top of history` If you search for a word and it is already in your history, this moves it to the top of the list.

# Scratch Pad
## General Behavior
`Auto-clear Scratch Pad` When you copy the last chunk of text, the Scratch Pad will automatically be cleared to give you a clean pad to write on.

`Auto-Delete Scratch Pads On Close` If enabled, closing a Scratch Pad will be delete the data and removed from it memory. If disabled, you can re-open the same scratchpad using the `/scratchpad <id>` command, at the bottom of the Scratch Pad settings area, or via the `Scratch Pads` menu at the top of any Scratch Pad.

`Confirm Scratch Pad Delete` If enabled, a dialog box will ask if you want to delete the pad or hide.

## Marks & Tags
`OOC Tags` These are the tags you want to use to denote that the text you are sending is OOC or "Out of Character". 

`On By Default` Scratch pads will open with OOC tags on by default.

`Continuation Marker` The continuation marker is the mark that is placed at the very end of any text chunk to denote that there are following posts. This employs two parsed variables; `#c` and `#m`. `#c` will always be replaced with the _current_ chunk number. `#m` will always be replaced with the _total_ number of chunks. You can safely replace the setting with something like `(c)` if you prefer to just use that popular marker. The default is `(#c/#m)`.

`On Last Chunk` This marks whether or not the last chunk will have the continuation marker on it. This is good for the default as having `(3/3)` on the last one makes sense. However, if you prefer to use something like `(c)`, disabling this setting will prevent the last one from having the continuation mark.

## Text Input Options
`Maximize Input Area` Enabling this will completely disable the chunk preview and the text input area will take up the entire major portion of the Scratch Pad. This is great if you just want to see your text and trust that Wordsmith's formatting is correct. 

`Input Height` This is the height of the text input area measured in lines of text.

## Open Scratch Pads
This is a list of all open Scratch Pads, including both shown and hidden. You can use this to re-open a hidden pad, close a pad, or close all pads.

# Aliases
This is where you can create alias commands for chats. This can be used for time saving, especially if you frequently use `/tell` with a specific individual.
<img width="548" height="143" alt="image" src="https://github.com/user-attachments/assets/89cc0264-3466-4213-af91-15224e2ef77f" />

To create an alias, fill in the information and hit the `+` button before hitting `Apply`. If your alias does not have an `X` button on the end, it is _NOT_ created yet.

# Spell Check
`Auto-Spell Check` When enabled, Scratch Pads will automatically check for spelling errors after a brief pause in your typing.

`Ignore Hyphen-Terminated Words` Ignore words that end in a hyphen. This is most useful for roleplay wherein you are emulating a word being cut off.

`Fix Spacing` When enabled automatically remove double spaces from your text.

`Maximum Suggestions` The maximum number of word suggestions for the spell checker to offer. Note that very high values can slow down the spell checker.

`Reload Dictionary` Re-download the dictionary from Github

`Dictionary Selection` This allows you to switch which Dictionary you are using. You can use provided dictionaries (preceded with "web:") or local dictionaries if you install them (preceded with "local:"). To install custom dictionaries, please refer to the FAQ page.

`Custom Dictionary Entries` A comprehensive list of every word that you have used the "Add To Dictionary" feature with. You can use this delete individual words or you can hit Delete All if you choose.

# Linkshells
Here is where you can assign nicknames to your linkshells by replacing the number with whatever name you prefer.

# Colors
Adjust the colors for channel headers and spelling errors.