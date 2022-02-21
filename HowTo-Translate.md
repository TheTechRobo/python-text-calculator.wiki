You are probably thinking...

"Yeah, sure, it's great and all, but **there's more to the world than French and English**!"

REALLY?!?!?!

Just kidding, I know. So, that's why I am making this guide.


## Ok, so how do I do it??

Select the one that fits best.

<details><summary><b>I am adding a NEW LANGUAGE to Palc.</b></summary>

\*\* Note : Most of these instructions are for Poedit. \*\*

First, go into the `locales` folder. Copy-paste `en` to the two-letter language code of the new language. Go into the `LC_MESSAGES` folder. Now, **Delete `base.po` and `base.mo`**. Open up Poedit and select <kbd>File</kbd> -> <kbd>New from PO/POT</kbd>. Make sure that `PO Translation Files` is selected in the bottom right, rather than `POT translation files`. Go into `en`/`LC_MESSAGES` and choose `base.po`. Choose your Language from the dropdown. Save the PO file into `locales/<code>/base.po`. Choose "Update from Sources"; choose the folder you cloned Palc into as the base path. Press OK. Now translate away! Once your done, of course, you need to make Palc aware of the new language. Go to `locales/CONFIG` and edit `config.py`. Inside is a hashmap named GETTEXT_NAMES. Each entry is `"Name of the language (e.g. English, Français, Deutsh)": "two-letter code"`.

</details>

<details><summary><b>I am updating an existing language.</b></summary>

Open up your favourite PO-editing software (Poedit is great for noobs!) and modify the `base.po` file for that language to your heart's content. (If you don't know what a folder name corresponds to, check `CONFIG/config.py`; it has mappings that look like `"Name of language": "folder name"`.

</details>

Thank you so much!