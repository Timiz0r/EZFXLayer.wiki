<!-- note that this manual is designed to be used by non-programmers -->

# Manual
## Installation
During prerelease, there are two ways to install EZFXLayer. Both work perfectly fine and depend on your scenario.


### Via Git
This is the easiest one! First, copy this URL to your clipboard:
`https://github.com/Timiz0r/EZFXLayer.git?path=/Packages/com.timiz0r.ezutils.ezfxlayer#0.0.1-prerelease5`

Open the Package Manager window.
![open package manager via Window->Package Manager](Manual/open-package-manager.png)

Select `Add a package from Git`, paste in the copied URL, and hit Enter.

![hit the plus button and add a package from git](Manual/add-package-from-git-url.png)

### Via package registry
This is slightly more advanced, but it's what we'll be supporting more in the future.

In Windows, navigate to your Unity project's Packages folder. Open the `manifest.json` file in your text editor
of choice, such as Notepad.

First, either add this `scopedRegistries` section, or add the scoped registry to the existing section.

```json
  "scopedRegistries": [
    {
      "name": "EZUtils",
      "url": "https://pkgs.dev.azure.com/timiz0r/EZUtils/_packaging/EZUtils/npm/registry/",
      "scopes": [
        "com.timiz0r.ezutils"
      ]
    }
  ]
```

Then, add the package to the `dependencies` section.

```json
{
  "dependencies": {
    "com.timiz0r.ezutils.ezfxlayer": "0.0.1-prerelease5"
  }
}
```

## Uninstallation
EZFXLayer can be removed from a project via the Package Manager window mentioned above.
Simply ensure it's showing `In Project` packages, select the EZFXLayer package, and hit the `Remove` button.

![viewing in project packages to select and remove EZFXLayer](Manual/uninstall-ezfxlayer-package.png)

## Prerequisite project setup if trying out
There is normally no prerequisite setup required. Additionally, there is no need to backup your project either, though
you are free to do so. EZFXLayer does not overwrite anything, and it only touches avatars in a scene.
If you want to try out EZFXLayer without disrupting your normal avatars, you can duplicate your scene.
One way of doing so is to press `Ctrl-Shift-S`, and save the scene as a new file.
Later on, you can find your previous scene in the `Project` window, and double-click it to return to it.

## Create GameObjects to hold configuration
First, hit `Ctrl-Shift-N`, followed by `Alt-Shift-N`. This will add two empty GameObjects to your scene.
While the names don't technically matter, it's good to name them to keep things organized.
Name the first one `EZFXLayer`. For the one inside `EZFXLayer`, name it after what you want to add a toggle for.
This example will be adding a hat, so it'll be named as such. Your hierarchy should look something like this:

![added an EZFXLayer gameobject and a child Hat gameobject](Manual/hierarchy.png)

## Reference configuration
EZFXLayer needs to know what `FX playable layer animator controller`, `VRC expression menu`, and `VRC expressions parameters`
to make a copy of and modify. Such is the purpose of the `reference configuration`.
Select your `EZFXLayer` GameObject, and, in the inspector, add an `EZFXLayer reference configuration`.

![in the inspector, Add Component, and select the right component](Manual/add-reference-configuration.png)

There are a series of three buttons to create new ones, but your avatar may already have them configured.
First, hit the `Populate from first avatar` button to use the assets from the first avatar. You may also choose to
provide them manually.

![populate from first avatar](Manual/populate-from-first-avatar.png)

In this example, there is only an FX controller configured on the avatar, not a menu nor parameters.
The other two buttons can be used to create basic version of these assets.

![create basic menu and parameters](Manual/create-default-menu-parameters.png)

## Animator layer configuration
EZFXLayer now needs to be configured to create toggles into the assets configured in the reference configuration.
Into the other GameObject (`Hat` in this example), add an `EZFXLayer animator layer configuration` component.

![in the inspector, Add Component, and select the right component](Manual/add-layer-configuration.png)

Here's what the default configuration looks like once created. The name was generated based on the GameObject name,
so there's no real need to change it.

![default layer configuration with no changes](Manual/default-layer-configuration.png)

### Menu path
The default menu path will create the toggle in the very first set of controls when opening the radial menu in VRChat.

If set to, for instance, `Clothing`, a submenu `Clothing` will be created or populated, and the toggle will be found there.
If set to, for instance, `Clothing/Head`, a submenu of `Clothing` will be created or populated,
within it another submenu of `Head` created or populated, and the toggle will be in that `Head` submenu.

For this example, the `Clothing` menu path is used so that future clothing toggles can be put here.

![menu path setting set to `Clothing`](Manual/clothing-menu-path.png)

### Animations
Skip the `Default animation` setting for a moment.

The rest of the `animation layer configuration` will be a number of `animation configuration`.
An `animation configuration` contains the things to animate when toggles are turned on and off.
EZFXLayer supports blendshapes and GameObjects. GameObjects can simply be turned on an off,
such as an article of clothing or some other gimmick added to the avatar.
Blendshapes are something configured on meshes that allow deforming the mesh across a value of 0% to 100%.
Examples include opening the mouth fully, closing it fully, or somewhere in-between.

There are two kinds of animations that exist: the reference animation and one or more (zero is possible but useless)
other animations.

#### Reference animation
The reference animation is a special animation configuration that always exists and cannot be deleted.
It defines the set of GameObjects and blendshapes that can be configured in other animations.
If a GameObject is added to the reference animation, it will be added and available in other animations.
If a blendshape is removed from the reference animation, it will be removed and become unavailable in other animations.
This ensures that it is not possible to forget to modify an animation -- a common error when done manually.

For this example, the the avatar's Hat GameObject will be dragged to the `Add GameObject` field to add it to the reference animation.

![dragging the Hat gameobject to the reference animation's gameobject field](Manual/add-hat-gameobject.png)

Furthermore, for this example, a blendshape will be added that can be used to open the mouth of this avatar.
Blendshapes are added by clicking the `Add blend shapes` button, navigating through the avatars and meshes in the scene,
and toggling the blendshapes of interest.

![clicking add blend shapes and navigating through to the right blendshape, then toggling it on](Manual/add-a-blendshape.png)

#### Other animations
Click the `Add animation` button to add an animation. Give it a useful name, like `Hat` in this example.

![clicking the add animation button and renaming it](Manual/add-animation.png)

All of the GameObjects and blendshapes from the reference configuration are in this new animation,
and they start off with the same value. Based on what the toggle is trying to achieve,
change these settings appropriately.

For this example, the Hat GameObject is activated, and the mouth is opened slightly.

![for new animation, set Hat gameobject active and あ blendshape to around 21](Manual/configure-hat-on-settings.png)

#### Default animation
The `default animation` is the animation that is used when resetting the avatar from the radial menu.
It can be set to any animation, including the reference animation.

For this example, the hat can be on by default by changing the default animation from `Default` to `Hat`.

![changing the default animation for the layer from Default to Hat](Manual/hat-default-animation.png)

## Generation
It's now time to take the authored EZFXLayer configuration and apply it to the avatars in the scene.
Go back to the reference configuration and click the `Generate` button.

![clicking the generate button found in the reference configuration component](Manual/generate.png)

### Avatar-side changes

To see the changes done in Play Mode, [Avatar 3.0 Emulator](https://github.com/lyuma/Av3Emulator) can be used.
Or, simply upload the avatar -- build and test, or normal upload -- and verify in VRChat.

The radial menu indeed has a Clothing submenu.

![there is a clothing submenu in the radial menu](Manual/radial-menu-clothing.png)

Within that submenu, there is a Hat toggle that is already enabled.
The avatar also has the hat on and mouth slightly open.

![hat toggle and avatar with right look](Manual/radial-menu-hat-and-avatar.png)

Toggling the hat off removes the hat and closes the mouth.

![toggle off, hat off, mouth closed](Manual/radial-menu-toggle-off.png)

Pictured avatar is [Asty](https://booth.pm/ja/items/3559375) by Furriverse.  
Hat is from the [Witch Costume for Lila](https://booth.pm/ja/items/4170921) by Clil.

### Unity Editor-side changes
First, every avatar in the scene has been changed to use the same FX playable layer, menu, and parameters.
It is not currently possible to create toggles for specific avatars in a scene,
nor is it possible to exclude avatars from receiving configuration from within a scene.
The only workaround for this is to keep them in separate scenes. Eventually this will be supported.

One benefit is that, even if some toggles do nothing, all the submenus and toggles are in the same position and don't
change from avatar to avatar.

Here's what it looks like within the example avatar:

![fx layer, menu, and parameters changed to use EZFXLayer_ files](Manual/example-avatar-generation.png)

Notice that the assets being used aren't the assets in the reference configuration.
Instead, they were copied, modified, and saved.
The originals are completely unchanged, so, if there was some issue, no damage has been done.
This is why project backups should not be necessary.

## Removing configuration
`Animator layer configurations` can be removed either by removing the component or
deleting the GameObject containing the component.

![deleting a layer by either deleting the GameObject or removing the component](Manual/delete-layer.png)

Other animations, but not the reference animation, can be removed by clicking the `X` button next to the name of the
animation.

![hitting the x button to remove an animation configuration](Manual/remove-animation.png)

GameObjects and blendshapes can be removed by going into the reference animation (not other animations) and
clicking the `X` button next to them.

![hitting the x button to remove gameobjects and blendshapes](Manual/remove-gameobject-blendshape.png)

For this example, the blendshape to move the mouth will be removed, leaving only the Hat GameObject.
To apply the changes, [go back and hit the `Generate` button again](#generation). 
There is now only one GameObject and no blendshapes.

![remove the blendshape meant to open the mouth](Manual/removed-blendshape-for-mouth.png)

And the mouth is closed, as expected.

![the mouth of the avatar is now closed](Manual/avatar-mouth-now-closed.png)


## Advanced configuration
Not yet written
