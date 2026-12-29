# VRM Material Editor

A lightweight browser editor for **VRM 0.x and VRM 1.0**.

## Features
- Load and preview VRM 0.x locally in the browser.
- Inspect material slots and edit base color, alpha, texture, alpha mode and double-sided state.
- Convert the selected material between Standard, Unlit and MToon while retaining base-color texture references.
- Edit MToon shade color, shading shift, toony, outline mode, outline width, outline color and outline lighting mix.
- Copy MToon shading and outline settings from a reference material.
- **Convert ALL materials used by all mesh primitives to Unlit** in one action, including multiple material slots.
- Preserve base-color texture references, base-color factors, alpha mode/cutoff and double-sided settings.
- Export the edited model as a VRM/GLB file.
- Preserve embedded texture data and export the edited model as VRM/GLB.

## Material conversion and MToon

The editor keeps the glTF base-color texture slot when switching between Standard, Unlit and MToon. VRM 0.x MToon material properties are synchronized with the glTF texture reference. Outline controls map to VRM 0.x MToon properties and VRM 1.0 `VRMC_materials_mtoon` fields. Reference MToon Shading copies the shade and outline values from another material; apply the material changes before exporting.

## Unlit conversion
The bulk conversion updates the glTF `KHR_materials_unlit` extension and aligns the VRM 0.x `extensions.VRM.materialProperties` entries. It chooses the VRM 0.x Unlit shader variant from the material alpha mode and texture usage. It does not add fake UniVRM metadata.

## Privacy
Model processing runs in the browser. The model is not uploaded by this page.

## Important
This is a preview build. Test exported files in the VRM applications you use. Compatibility with every VRM 0.x importer is not guaranteed.
