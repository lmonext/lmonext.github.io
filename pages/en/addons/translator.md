# Translator (translations)

**Addon:** `lmonext_addon-translator` · Menu item **Translations** in the admin area

## What does it do?

The **translation editor** edits the language files of LMOnext and its addons directly in the admin area. You see two languages side by side, add missing texts and can optionally have them translated automatically with **DeepL**.

## Usage

1. Choose a **language file**, separated into **Core** and **Addons**.
2. The table shows **key**, **German (DE)**, **English (EN)** and a **status**: **OK**, **EN missing**, **DE missing** or **Empty**. At the top are the total number of keys and the number of missing ones. **Filter** and **Show missing only** help with searching.
3. Enter texts and click **Save**. If the English file is missing, it is created anew when saving.
4. With **New language** you create another language. The language code consists of 2 or 3 letters (a to z). Source and target language must not be identical.

## Translating automatically with DeepL

First store your **DeepL API key** (**Save API key**). You get a free key at deepl.com (500,000 characters per month included, free keys end in `:fx`). Afterwards **Translate missing …** translates all missing keys automatically, after a confirmation prompt.

> **Note:** The server must be able to reach DeepL over the internet. Check machine translations before you publish them.

As a protection, saving aborts if the new values contain significantly fewer translations than before. That indicates an error; nothing is changed then.

## Making a new language usable

With **New language** you only create the language files. For LMOnext to also offer and load the language, its code must be in the list `AVAILABLE_LANGUAGES` in the file `lang/i18n.php`. Out of the box, German (`de`), English (`en`) and Dutch (`nl`) are entered there. Entering it is a change to the code that the addon does not do for you. The addons' texts are also only loaded for the languages in this list. A fully translated addon language file therefore stays invisible as long as the language code is missing there.

> **Update note:** During an update of the core, bundled files are overwritten, including `lang/i18n.php` and the language files `de.php` and `en.php`. Only your own files that are not contained in the release are safe. Therefore note your changes to `lang/i18n.php` and check them after every update (see [Update](#getting-started/5-update)).
