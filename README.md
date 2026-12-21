# Translate Clipboard

Translate Clipboard is a GNOME Shell extension that shows translations in a pop-up near your pointer. Translate selected text automatically or use a keyboard shortcut when you need it. Choose Google Translate or an LLM provider, configure your target languages, and listen to translations with text-to-speech.

To share text or a link with another device, copy it and choose **Generate QR Code from Clipboard** from the panel menu. QR codes are generated locally. Translation and text-to-speech may send text to the configured services.

## Build and install

Make sure `make`, `gnome-extensions`, and GNU gettext (`msgfmt`) are installed. Run the following commands from the repository root.

To build the extension package without installing it:

```sh
make
```

The package is written to `build/translate-clipboard@lsnow.github.io.shell-extension.zip`.

To build and install the extension for your user account:

```sh
make install
```

`make install` runs the build automatically and replaces any existing user installation. Run it without `sudo`.

Log out and back in, then enable **Translate Clipboard** in the GNOME Extensions app or run:

```sh
gnome-extensions enable translate-clipboard@lsnow.github.io
```

## Credits

Inspired by Tudmotu's clipboard-indicator, gufoe's text-translator, and sevenuz's gnome-translate-indicator.
