## About

https://github.com/ericchase/webapp--pixel-editor

I finally got tired of subpar image editing software. I've worked with dozens, and every single editor comes with its own cons.

What I'm looking for without compromise:

- Fast Startup
  - No dialogues.
  - No questions.
  - No requests. (Save it for the about window.)
- Drag-and-drop File Support
  - Don't ask me questions, just open the image for editing.
- Selection Tool for Pixels and/or Units
  - Must be easy to use and intuitive.
- Image Resize Tool
  - Only resize the image.
  - Do not resize the canvas.
    - Provide an option to also resize the canvas if feeling generous.
  - Do not resize the selection.
- Canvas Resize Tool
  - Only resize the canvas.
    - Provide an option to also resize the image if feeling generous.
  - Do not resize the image.
  - Do not resize the selection.
- Selection Resize Tool
  - Only resize the selected pixels/units.
  - Do not resize the canvas.
  - Do not resize the image.
- Saving Images
  - Give me two simple buttons on the quick access bar: `Overwrite` and `Save as`.
  - Remember the last folder I saved to.
  - Give me a list of frequently saved to folders if feeling generous.
    - Sort by name or something stable! Do not sort by most recent. Humans do not work well with randomly changing UI.
- PNG Transparency Support
  - A given, but wanted to mention it because old Microsoft Paint does not seem to support transparency.

Here is a list of the most popular ones and why they don't meet my requirements:

- **Notes**
  - Most software do not have a selection resize tool, so I don't bother mentioning it. Almost all of them do have some kind of transform tool.
  - So far, all image resize tools also resize the canvas, begging the question: why have a canvas resize tool?
    - Believe it or not, Microsoft Paint's `Resize` tool DOES support resizing just the image via selection AND the canvas with image. There is a separate method under `File > Properties` to resize the canvas separately from the image. Insane, but factual.
- **Not Tested**
  - MediBang [latest version] (https://medibangpaint.com/en/) $49.99
  - Sketchbook (https://www.sketchbook.com/) $24.99
- Aseprite (https://www.aseprite.org/) (aka LibreSprite)
  - Main Contention
    - The `Sprite > Sprite Size...` tool resizes the image as well as the canvas, with no option to not do this. Has a percentage option.
    - The `Sprite > Canvas Size...` tool resizes _just_ the canvas as advertised, but also has no option to resize image as well. Does not have a percentage option.
  - Extras
    - The gui is quirky. The settings offers a fair amount of customization; but no matter how much I adjust it, I can't get it "just right".
    - I'm not a fan of its font rendering, even when changing the font family to something readable.
    - It's more of an animation editor rather than pixel/image editor.
- GraphicsGale (https://graphicsgale.com/us/)
  - Main Contention
    - There is no image resize tool. (Selection transform does not count.)
    - The `All Frames -> Enlarge Canvas...` tool increases canvas size. You are not allowed to decrease the size.
  - Extras
    - Seems like another animation editor.
    - The UI is very old. I hate to say it, but classic Microsoft Paint has a better UI.
- Pyxel Edit (https://pyxeledit.com/)
  - Main Contention
    - There is no image resize tool. (Selection transform does not count.)
    - The `Document > Resize canvas...` tool resizes the canvas as advertised. No option to resize image as well. Does not have a percentage option.
  - Extras
    - Startup delay via temporary dialogue.
    - It's more of a tile editor rather than pixel/image editor.
- Piskel (https://www.piskelapp.com/)
  - Main Contention
    - There is no image resize tool.
    - The right side bar's `RESIZE` tool resizes the canvas with an option to resize content as well.
  - Extras
    - Just not enough.
- Lospec Pixel Editor (https://apps.lospec.com/pixel-editor)
  - Main Contention
    - No drag-and-drop support.
    - The `Edit > Scale sprite` tool resizes the image as well as the canvas, with no option to not do this. Has a percentage option.
    - The `Edit > Resize canvas` tool resizes the canvas. No option to resize the image as well.
  - Extras
    - The UI is a bit janky. Acceptable, but barely.
- Cosmigo Pro Motion (https://www.cosmigo.com/pixel_animation_software)
  - Main Contention
    - There is no image resize tool.
    - The `Frame > Resize Canvas...` tool resizes the canvas with an option to resize the image as well. Has a percentage option.
  - Extras
    - UI is a bit complicated and cluttered.
    - Startup a bit slow.
    - Another animation software.
- PixiEditor (https://pixieditor.net/)
  - Main Contention
    - The `Image > Resize image` tool resizes the image as well as the canvas, with no option to not do this. Has a percentage option.
    - The `Image > Resize canvas` tool resizes the canvas. No option to resize the image as well.
  - Extras
    - Startup a bit slow.
    - Startup delay via splash image.
    - Not much else to say.
- GIMP (https://www.gimp.org/)
  - Main Contention
    - The `Image > Scale image...` tool resizes the image as well as the canvas, with no option to not do this. Has a percentage option.
    - The `Image > Canvas size...` tool resizes the canvas. No option to resize the image as well. Has a percentage option.
    - The `Tools > Transform Tools > Scale` tool (has quick access button) resizes the selection in such a way that I expect the `Scale image` tool to do. Has a percentage option. So far, the only software other than Microsoft Paint to remotely make this process reasonable. However, the UI still sucks.
  - Extras
    - Startup is extremely slow.
    - The UI sucks. It is slow to use.
    - The slowdowns are keeping GIMP from being a reasonable pick.
- FireAlpaca (https://firealpaca.com/)
  - Main Contention
    - The `Edit > Image Size...` tool resizes the image as well as the canvas, with no option to not do this. Has a percentage option.
    - The `Edit > Canvas Size...` tool resizes the canvas. No option to resize the image as well.
  - Extras
    - Startup is a bit slow.
    - Startup delay via delayed popup.
    - It's more of a painting software.
- MediBang Paint Pro [old version] (https://medibangpaint.com/en/)
  - This is a reskin of FireAlpaca, or FireAlpaca is a reskin of this.
  - Extras
    - Startup delay via 5+ popups. Yes, 5. Multiple requests for internet access.
      - Can ignore them by spamming escape key, but this is not preferable.
- SAI (https://www.systemax.jp/en/sai/)
  - Requires Admin privilege to launch.
  - Wants to scan the entire computer for previous installations. Cannot decline.
  - No thanks.
- Clip Studio (https://www.clipstudio.net/en/)
  - Wants internet access.
  - Does not seem to function without internet access.
  - Requires registration for free trial.
  - No thanks.

Remember, these are just some of the ones I have used before and gave another chance. In conclusion, the best pixel editors that exist right now are Microsoft Paint and GIMP. I'm not saying they are good. They are just better than the dozens I have ever used.

## Build Tools V4

For information about my TypeScript library and Build Tools, please visit:

- https://github.com/ericchase-library/ts-library
- https://github.com/ericchase-library/ts-templates-website

## Copyright & License

**TL;DR:**

> This code is truly free and open source, licensed under the Apache 2.0 License. If you make a copy, _I humbly ask_ that you include the text from the `NOTICE` file somewhere in your project. **_You are not required to!_** You are also not required to include the original `LICENSE-APACHE` or `NOTICE` files, and I would prefer just a copy of the `NOTICE` file text or a link to this repository instead. You can use and modify this code however you like, including using a proprietary license for your changes. The only restriction I maintain is under clause 3 of the Apache 2.0 License regarding patents. If you find any potential license violations within any of my projects, please contact me so that I may resolve them.

A longer explanation can be found in the `README.md` file at https://github.com/ericchase-library/ts-library.
