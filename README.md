# Twitter View Original Images (twOpenOriginalImage)

## Install

1. Install [ScriptCat](https://docs.scriptcat.org/en/) **or** [Tampermonkey](https://www.tampermonkey.net/) **or** [Violentmonkey (mv2)](https://violentmonkey.github.io/) (or any other userscript manager)

2. Install userscript: [twOpenOriginalImage.user.js](https://github.com/Coxxs/twOpenOriginalImage/raw/main/twOpenOriginalImage.user.js)

## Version History

### 0.1.24
- Fix for new Twitter (X) UI

### 0.1.23
- Initial support for new Twitter (X) UI

### 0.1.22
- Handle URLs like `/media/example.jpg?name=orig` correctly

### 0.1.21
- Update dependencies

- Disable removed API

### 0.1.20
- Allow customizing Actions on Click / <kbd>Alt</kbd>-Click / <kbd>Shift</kbd>-Click:
    - Display all in one page (Default: Click)
    - Display one image per page (Default: <kbd>Alt</kbd> + Click)
    - Download selected image (Default: <kbd>Shift</kbd> + Click)
    - Download all images
    - Download as ZIP

- Remove dependency on external language files

### 0.1.19
- Fix settings menu ([#5](https://github.com/Coxxs/twOpenOriginalImage/issues/5))

- Fix script is not activated when first media is a video ([#4](https://github.com/Coxxs/twOpenOriginalImage/issues/4))

### 0.1.18
- Fix image not centered due to Twitter (X) update. ([#3](https://github.com/Coxxs/twOpenOriginalImage/issues/3))

### 0.1.17
- Support `x.com` domain.

### 0.1.16
- Final version by furyu.

## License
[MIT](https://github.com/Coxxs/twOpenOriginalImage/blob/main/twOpenOriginalImage.user.js)
