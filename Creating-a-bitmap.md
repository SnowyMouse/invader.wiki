This guide will tell you how to create a bitmap tag using invader-bitmap.

# Choosing an image editor

To create a color plate, you will need a raster image editor. Traditionally, Adobe Photoshop has been the main tool people have used in the past for editing Halo bitmaps, but there are free and open source options such as [Krita](https://krita.org/en/) or [GIMP](https://www.gimp.org/) which will work just as well well.

Please note that this tutorial will not teach you how to use an image editor. If you want to learn how to use Photoshop, Krita, or GIMP, there are many tutorials on the Internet.

# Setting up the color plate

A color plate is a bitmap that contains all bitmaps to be put into the image editor. Therefore, you should create a bitmap that can fit all of your bitmaps in it.

On the top row of pixels, it can contain between 0 and 3 reserved colors:

- Transparency - This is used for spacing out individual pixels
- Sequence divider - This is used for separating bitmap sequences
- Spacing - This is used for changing the horizontal registration point of a bitmap

![Example colors](https://i.imgur.com/rlKKuTo.png)

These colors are specific to the color plate, itself, and will be replaced with 100% transparent black if used in a bitmap. Therefore, you should pick three colors you do not intend to use in any bitmap.

So, if you want transparency to be blue, you would set the first pixel to be #0000FF. If you wanted the sequence divider to be yellow, you'd set the second pixel to be #FFFF00. If you wanted the spacing to be orange, you'd set the third pixel to #FF7F00. The rest of the row must be the transparency color. If you don't want to set this, then you need to ensure that one of the colors after the third pixel is not the same as the transparency pixel. This is the only way to use all 16.78 million colors in a bitmap, but it limits you to only one bitmap total.

> **Note:** All of your bitmaps must be a power-of-two width and height (e.g. 32x256) unless the bitmap type is set to Sprites (generates sprite sheets instead of bitmap sequences) or Interface Bitmaps (generates no mipmaps).

If you want to use a sequence divider, make sure the second row of the color plate is filled with the sequence divider color. Then, when you want to make another bitmap sequence, create another horizontal row in between the sequences.

> **Note:** The sequence divider color is treated as transparency if the first pixel on a row is not the color. So, this color can be used for creating visual guides for editing purposes.

Colors used for spacing can be used to horizontally offset, while relative placement of the bitmap from the sequence divider vertically offsets the registration point. Registration point does not affect textures used for shading objects or level geometry, but it can affect HUD elements and particles.

> **Note:** If you want a bitmap to be centered horizontally and vertically, do not use spacing colors and make sure the bitmap is vertically centered between the sequence borders. If the sequence borders are an even number of pixels, this is simple.

Here is an example color plate:

![Example color plate](https://i.imgur.com/nEwxU8W.png)

invader-bitmap supports lossless formats such as TIFF, PNG, and TGA. Saving as a PNG or TGA presents the least hassles, as libTIFF may have issues with certain TIFFs saved by image editors.

> **Note:** To keep your tags organized, we recommend putting bitmaps inside of a folder called "bitmaps" unless the bitmap is used for lightmaps. For example, `data/invader_tutorial/bitmaps/example_color_plate.png`

# Generating the bitmap tag

You can generate your bitmap tag using invader-bitmap. If the bitmap tag exists, any settings used in that will be re-used in invader-bitmap unless overridden with a command-line argument.

For example, if your bitmap is at `invader_tutorial/bitmaps/example_color_plate`, you can use this command to generate the bitmap tag:

```
invader-bitmap invader_tutorial/bitmaps/example_color_plate
```

By default, invader-bitmap will create a 32-bit 2D texture with the default usage. You can see the other options by using the -h argument.

If everything was done correctly, you will see output such as this:

```
Found 5 bitmaps:
    Bitmap #0: 64x64, 6 mipmaps, X8R8G8B8 (32-bit color) - 0.021 MiB
    Bitmap #1: 64x64, 6 mipmaps, X8R8G8B8 (32-bit color) - 0.021 MiB
    Bitmap #2: 128x64, 6 mipmaps, X8R8G8B8 (32-bit color) - 0.042 MiB
    Bitmap #3: 128x64, 6 mipmaps, X8R8G8B8 (32-bit color) - 0.042 MiB
    Bitmap #4: 32x64, 5 mipmaps, X8R8G8B8 (32-bit color) - 0.010 MiB
Total: 0.135 MiB
```

# Previewing the bitmap tag

You should preview your bitmap to make sure everything looks correctly.

In invader-edit-qt, you can navigate to your bitmap. Alternatively, you can quickly open your bitmap tag in invader-edit-qt from the command line like this:

```
invader-edit-qt invader_tutorial/bitmaps/example_color_plate.bitmap
```

Once you've opened your bitmap tag, click "Preview bitmap" at the top of the window and you will see your bitmaps.