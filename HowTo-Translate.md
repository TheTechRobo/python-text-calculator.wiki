You are probably thinking...

"Yeah, sure, Ittussarom, it's great and all, but **there's more to the world than French and English**!"

REALLY?!?!?!

Just kidding, I know. So, that's why I am making this guide.


## Ok, so how do I do it??
I was getting there! Anyway, to do it, all you have to do is get the source code (including the `locales` directory) and install [Poedit](https://poedit.net). Then, if you are creating a new translation, launch Poedit and choose **File > New from PO / POT file**. Find and choose the `locales/fr/LC_MESSAGES/base.po` file. **Do not choose the English base, it does not have the comments on if statements.** You may need to choose from the drop down menu instead of "POT Translation Templates" you need to choose "PO Translation Files". Wait a second for an error dialog box to appear with something like `\a is not allowed`; click OK. Then choose your language from the drop down - don't worry if it freezes for a second, it happened to me. Then, translate away! (Make sure to PR the new files when you're done.)

But it's even easier if you just want to *update* an existing translation: just do File > Open and select the .po file you want to modify! Then save and PR your changes.

## THANK YOU SO MUCH FOR TRANSLATING PALC!!!
It means a WORLD to me.