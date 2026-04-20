# GitHub versions

## v5.1.0

* The patch is now based on [**io_scene_fbx_compat**](https://github.com/Un-Drew/io_scene_fbx_compat), making it backwards-compatible with all Blender releases from **2.81 to 5.1** (now it's a single .zip file). Existing functionality should be unchanged (except the changes below).
* New setting: `Export > Armature > UE3 - Force Aligned Scaling`. This converts any use of the **'Full'** Inherit Scale mode to **'Aligned'**, while trying to preserve the scale anim as much as possible. It's not 100% accurate, but it makes **'Full'** scale anims look less broken in AHiT.
* New setting: `Export > Armature > UE3 - Export Scale Inheritance`. Disables the patch's Inherit Scale logic (for consistency with a similar import setting).
* Added support for the **'Average'** Inherit Scale mode.
* Exporting armatures and animations with mixed Inherit Scale is now a bit more accurate (e.g. **'None'** parented to **'Aligned'**).

## v4.3.1

* Fixed an oversight when having Local Location and/or Relative Rotation disabled on bones with a special Scale Inheritance. This would cause incorrect transforms, as if the settings were enabled.
* Renamed Import and Export buttons, so, when using drag-n-drop, the patched add-on can be differentiated from the vanilla one.
* New setting: <ins>Import > Animation > UE3 - Set action domains</ins> - Controls whether imported actions should be locked to the appropriate ID (object data) type. This can help you avoid assigning (and irreversibly locking) actions to the wrong type later down the line.
* New setting: <ins>Import > Armature > UE3 - Connect Children</ins> - Allows toggling whether the add-on should try to connect child bones to the parent on import.

## v4.2.0

* Turned the patch into a separate add-on, so replacing the original add-on's files is no longer necessary! This also means that this patch gets its own Import/Export options, rather than replacing the original ones.
* Replaced <ins>UE3 Batch Export NLA Strips</ins> with <ins>UE3 - Batch Export Anims</ins>. This uses a faster method, and also supports Actions - not just NLA. As a result, some settings have been moved to <ins>Export > Animation</ins>, since it makes more sense to have them there.
* New setting: <ins>Export > Animation > UE3 NLA - Modular Anim Support</ins> - On export, merges any horizontally chained NLA strips, plus any additive strips stacked on top, into a single animation. This way, they don't have to be baked manually before exporting.
* New setting: <ins>Export > Animation > UE3 - Remove prefix from anim names</ins> - This removes the object prefix from action names, which is normally added by the vanilla FBX add-on.
* New setting: <ins>Import > Armature > UE3 - Import Scale Inheritance</ins> - Controls whether the Inherit Scale bone property is imported or not. (Previously, it would always be imported, which could be intrusive in some situations.)

# Legacy versions

## v4.0.2

* When the armature/empty "bones" are skipped on export, they will now apply their transforms to their children, such that skipping them won't make a difference in the bone positions in UE3.
* Removed redundant Anim Hotfix, as the above fix removes any need for it.
* Added support for 'Aligned' and 'None' Inherit Scales in bones, as those are the only scale formats that can import non-uniform scales correctly in AHiT.
* Added an option which, when exporting the default pose, uses the Rest Position (rather than the current Pose Position). This "default pose" usually doesn't matter, but for AHiT, it ensures it imports scale animation correctly.
* Added a way to batch-export NLA animations as separate files, so UE3 can import them at their correct time lengths. This, obviously, requires these animations to be pushed down to the NLA stack.
* Added an option to rewrite bone matrices using double precision. May fix rotation issues that only occur when imported outside of Blender. Though, keep in mind, this is highly experimental, and could introduce other issues!
* Added an option to import FPS only if it's found in the FBX file. This can also be used to skip importing the FPS entirely.
* Updated some of the patch's comments with newfound info/corrections.
* All files included, to prevent compatibility issues in the future.

## v3.6.1

* No patch changes. Only reimplemented into Blender 3.6.1 to include its add-on changes.

## v3.6.0

* Redid the Importer fix. It should no longer have any compatibility issues with non-unreal files. Updated the import setting's Tooltip to reflect this change.
* Fixed an oversight I made in an If statement in the export script.
* Added ReadMe which contains install instructions.

## v3.5.0

> [!NOTE]
> Renamed to "Blender FBX Patch" since it introduces edits to the Importer.

* Added a fix for the FBX Importer, so it doesn't interpret the Root bone of the skeleton as the Armature object. This means that a Root bone won't have to be manually added and weighted, for models imported from the Editor.
* Added options for the Root bone fix, both for the Importer and Exporter. If, for whatever reason, you need to disable the root bone fix for either of them, you can do that.
* Moved all options under the Armature category.
* Slight changes to comments.

## v3.4.0

* Fixed hotfix not taking the Armature's scale into account.

## v3.3.0

> [!NOTE]
> Initial Release. Used to be called "Blender FBX Anim Scaling Fix".

* Added Root bone Export fix.
* Added Anim Hotfix.
