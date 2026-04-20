# 1. Root bone fixes

By far the biggest compatibility issue between Blender and UE3 is how they handle a skeleton's root bone. When exporting an armature from Blender, Unreal treats that armature's object as an *extra* root bone. Symmetrically, when porting a mesh from Unreal to Blender, it causes the root bone to *disappear*. This makes it quite difficult to create custom meshes and animations for a pre-existing skeleton.

This patch fixes this, so the root bone is left intact on import and export:
* `Import > Armature > UE3 - Import Root as Bone`
* `Export > Armature > UE3 - Don't Add Armature Bone`

# 2. Animation batch-exporting

Although an FBX file can store multiple animations, Unreal won't be able to import their durations correctly. To work around it, this patch adds the option to export each animation to a separate FBX file:
* `Export > UE3 - Batch Export Anims`

# 3. Inherit Scale support

In Blender, a bone's [**Inherit Scale**](https://docs.blender.org/manual/en/latest/animation/armatures/bones/properties/relations.html#transformations) specifies how a bone should inherit the scale of its parent. Some important ones are:
* **'Full'** preserves the parent's scale and its direction. This one's the most intuitive, which is why it's the default.
* **'Aligned'** copies the parent's scale to its own axes, always applying parent X scale over child X scale, and so on.
* **'None'** ignores all parent scaling.

The official add-on only supports **'Full'**, but AHiT only supports **'Aligned'**, **'Average'** or **'None'**. As such, this patch adds rudimentary support for importing and exporting Inherit Scale:
* `Import > Armature > UE3 - Import Scale Inheritance`
* `Export > Armature > UE3 - Export Scale Inheritance`

This patch also adds an option to automatically convert a skeleton and its animations to **'Aligned'**:
* `Export > Armature > UE3 - Force Aligned Scaling`

Note, however, that **'Full'** is fundamentally different from other modes: it can easily inherit shear from its parent, while **'Aligned'** and **'None'** can't have any. It means that using `UE3 - Force Aligned Scaling` will never be 100% accurate with **'Full'**, but will usually look less broken. Here's an extreme example:

<img width="1950" alt="An extreme example of Force Aligned Scaling" src="https://github.com/user-attachments/assets/372a32f5-7510-4810-bea3-fad7ce2979a9" />

> [!NOTE]
> Alternatively, if you care about accuracy, you can manually use one of AHiT's supported modes (**'Aligned'**, **'Average'**, **'None'**), and make your animation with it in mind. Though, these modes are usually harder to work with.

# 4. Extended animation export features

* `Export > Animation UE3 NLA - Modular Anim Support` = If enabled, instead of exporting on a per-strip basis, it exports NLA animations on a per-track basis (strips in the same track are concatenated). Additive animations will also be baked into the track below.

* `Export > Animation > UE3 NLA - Force Export` = If enabled, all NLA tracks will be exported, including those that are muted (unticked).

* `Export > Animation > UE3 NLA - Only Animate Owner` = If enabled, each NLA animation will only keep track of its owner object (similarly to actions).

* `Export > Animation > UE3 - Rest Default Pose` = Exports an armature's Rest Pose as the Default (current) pose in the FBX file. Enabling fixes a rare bug with AHiT, where animations would otherwise import with an incorrectly multiplied scale, depending on the playhead's position.

* `Export > Animation > UE3 - Remove prefix from anim names` = Removes the object prefix from action names. Works well with batch-exporting anims.

# 5. Other small additions

* `Import > Animation > UE3 - FPS import rule` = Because some FBX files (e.g. those from AHiT) may have a missing/incorrect the FPS value, this setting lets you customize when FPS gets imported:
    * `Always import` = Vanilla behaviour. Imports FPS as 25 when missing.
    * `Only if found` = Only imports FPS if the file defines it.
    * `Never import` = Ignores the files FPS value, keeps the existing value.

* (Only in 4.3 and older) `Import > Animation > UE3 - Set action domains` = Blender tries to restrict actions to a specific type or data block. However, the official add-on can sometimes fail to restrict an action, making it possible to assign, e.g., a shape key action to an Object, and thus locking the action to that type forever. If this setting is on, the patch will ensure actions are properly restricted to avoid this problem.

* `Import > Armature > UE3 - Connect Children` = Allows toggling whether the add-on should ever try to connect child bones to the parent on import. Enabling this (restoring vanilla behaviour) may break location animation, so it's recommended to keep disabled.

* `Export > Armature > UE3 - Matrix Double Precision` = **EXPERIMENTAL - Use with caution!** Sometimes, bone rotations exported from Blender may import incorrectly in other apps, but still look correct when imported back into Blender. This bug is presumably due to accuracy issues, so this setting exists to rebuild bone matrices using double precision.

