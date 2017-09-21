# Overview

The site uses an icon font for different icons used throughout the site for operations, disasters, social media icons, etc.  Icon fonts were chosen for the ability to scale and colorize the fonts easily.

The icons are created and maintained using [Icomoon](icomoon.io).  Instead of requiring an account to maintain and update the icon font, Icomoon works within the browser based on an imported JSON file that loads the current font and allows you to add, remove, or adjust the font face.  This allows us to share the ability of maintaining the font without a dependency on a single log-in for the icomoon website, in addition to allowing us to regenerate or update the font when new icons or adjustments are requested.

The fonts are stored on the Website Redesign Components Repo and are pulled into the Website Redesign using Bower.

# Updating The Font

First, ensure you have access to the [Website Components Repository](https://github.com/teamrubiconusa/website-redesign-components/) - if not, please contact Jeremy Miller.


## Step 1 - Get the JSON 

From there, [locate the](https://github.com/teamrubiconusa/website-redesign-components/blob/master/_icomoon/TeamRubicon/selection.json) `selection.json` file. This is a manifest for all of the existing icons in the font along with the UNICODE mappings for each one.

When imported into icomoon, the app will load the font along with any icons associated with it. Since any custom fonts are imported as SVGs, these get converted into coordinates that are stored in the JSON file that can be converted back. 

## Step 2 - Import the JSON

Once you've procured the JSON, import it into icomoon to maintain the font. 

1. Simply visit this URL to begin: https://icomoon.io/app/
_Note - You may want to create a (free) account so you can save the project, but this is unnecessary if we are decentralizing the font and saving it in the Github repo instead of only in icomoon_

2. Click on "Import Icons":

![image](https://user-images.githubusercontent.com/969755/29938615-3cc644c6-8e3e-11e7-940d-490c0c6b9075.png)

3. Select the `selection.json` file from your machine.

4. When it uploads, you should see the TR Font:

![image](https://user-images.githubusercontent.com/969755/29938692-6eba70ce-8e3e-11e7-9398-a5f74ab69f07.png)

Note that this screen is only to *select* which icons appear in your font. So, while it may show many fonts, only the ones with the yellow highlight are actually in the font. The number at the bottom of your screen will tell you how many icons are in your font selection.

![image](https://user-images.githubusercontent.com/969755/29938858-f5a04780-8e3e-11e7-9ec8-649869b81092.png)

## Step 3 - Make Edits and selections

### Removing 

To remove icons from the set, simply click them again to deselect them.

### Adding

To add icons to the set, you can use any of the existing free icons available, or upload new custom ones. 

To upload a custom one, there are two ways:

1. Create a new set - 

simply use the same "Import Icons" button at the top of the screen and select any SVGs you want to include to create a new set.

This will add the new icon(s) in an untitled set at the top of the selection screen: 

![image](https://user-images.githubusercontent.com/969755/29939305-490e6568-8e40-11e7-9d25-f9fb1456259a.png)

2. Import to existing set -

Select an existing set to import icon(s) to it directly. This will help with organization. You can also  do this by dragging and dropping your SVGs from your desktop onto an existing set.

![font-3](https://user-images.githubusercontent.com/969755/29939668-7b8918f2-8e41-11e7-9feb-060e7324be5e.png)

Note: For information on the proper SVG formatting, [visit and review this page](https://icomoon.io/#docs/importing).

### Editing

There are some editing functions inside of icomoon for updating names and other settings for the icons in your set. Should you need to do that, simply select the edit tool first, then pick your icon:

![edit-tool](https://user-images.githubusercontent.com/969755/29939834-1b2586f2-8e42-11e7-91f6-eaaf7a01d5fd.png)

![image](https://user-images.githubusercontent.com/969755/29939862-3aa41e94-8e42-11e7-8c74-ae76c9bf4647.png)


You will be presented with detailed information about that icon which you are free to edit. This screen will allow you to replace the existing icon with a new one if you need to do that, or duplicate it if need be. additionally, it gives some image editing ability, such as crop, rotate, and scaling.

## Step 4 - Export the JSON and the updated font files

Once you are happy with your set, you must now export it so that it gets tracked in the repo.

To do this, click on the "Generate Font" tab at the bottom right:

![image](https://user-images.githubusercontent.com/969755/29940232-72435706-8e43-11e7-8e2e-fcac95cac7db.png)

This will take you to a final review screen, where you can double-check the glyph names and make any edits. You can also use this screen to see how to use the font in markup and what its unicode character would be, by hovering over the area below the glyph.

![download-1](https://user-images.githubusercontent.com/969755/29940343-c439b938-8e43-11e7-9bec-06493ed86b86.png)

Clicking on this will show you helpful usage info:

![image](https://user-images.githubusercontent.com/969755/29940376-de538240-8e43-11e7-8c2a-1613ba0c59c8.png)

To edit a name of a font, hover over its title and the field is editable. Note that if you edit any existing font names, it may impact current usage so this is not recommended unless absolutely required.

When everything looks correct, you can export the fonts. To do so, look to the bottom right where the download button is:

![image](https://user-images.githubusercontent.com/969755/29940221-6502704a-8e43-11e7-800c-524fd2d1f5ce.png)

You will be handed a zip that contains the font files, a demo page, and an updated `selection.json`. From now on, this will be the file that edits are based upon.

## Step 5 - Commit updates to source control.

* In the `website-redesign-components` repo, replace the entire contents of the _icomoon folder with this updated ZIP.

### Sass Map

You should update the SASS Map file to reflect any new icons you added here:
`website-redesign-components/tree/master/_icomoon/TeamRubicon/_TeamRubicon.scss`

the format is:
```
name:unicode
```

This will allow you to refer to fonts inline using the following css class format:


```
<i class="icon-twitter"></i>
```

As long as the naming convention didn't change, you can render a font to the page quickly by using this format.

Simply replace `twitter` with the icon name of your choice, as labeled in the sass map.


## Step 6 - Release Changes

Once you've updated the font files, selection.json, demo files and sass map in the repo and merged to the `master` branch, tag a new release in the releases tab:

https://github.com/teamrubiconusa/website-redesign-components/releases

Increment the release number accordingly and add any relevant release notes. 
By incrementing the release, you'll let Bower know that it should get a new version of the font when `bower update` is run.

## Step 7 - Bower Update

Now, back on your local build, ensure `bower update` is run so that bower will go out and grab the updated sass map and font files.

WireDep will ensure that the sass map is included in your stylesheets, and the Manifest file for Asset Builder will ensure the fonts will be put into the `dist` folder when the `gulp` command is run. As long as you get the latest version of the font using `bower update` everything else should work. 

Sometimes, Bower will cache, so you can force it using `bower --force update`.
