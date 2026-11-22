# Design a 3D Printed Clay Stamp With Mirrored Text

A clay impression reverses the face that makes it. This exercise builds a one-piece stamp with a 30 mm working face, a 24 mm grip, and a tapered shoulder, then mirrors the embossed initials so the impression reads MKR.

Open a blank Solid Model project. You can inspect the editable project for the pre-mirror source and the mirrored copy, or load the finished STL directly for the slicing check.

[Editable RD project](https://api.reactor3d.xyz/tutorials/en/3d-printed-stamp-mirrored-text/resources/56f7da25-8793-4625-b7ea-46489182230a/download) · [Finished mirrored STL](mirrored-clay-stamp.stl)

## 01. Size the round stamp head

Create a cylinder on the XY grid. In the Browser, expand its part history and open Cylinder. Set the radius to 15 mm and the height to 8 mm. Name the part Stamp Head.

![The Stamp Head cylinder with a 15 mm radius and an 8 mm height in the Parameter Palette](step-01.webp)

## 02. Make the tapered shoulder

Select the lower circular edge of Stamp Head in Chamfer. Set the size to 3 mm and confirm. This leaves a 30 mm working face and a 24 mm lower ring for the grip.

![The selected underside rim of the stamp head with a 3 mm Chamfer preview](step-02.webp)

## 03. Align the grip beneath the head

Move Stamp Head to world X 40, Y 0, Z 20 mm. Create Grip as a second cylinder with radius 12 mm and height 22 mm. Move it to X 40, Y 0, Z 0 mm. Tab out of each coordinate field and check the value. The shared axis and 2 mm overlap give the parts material to combine.

![A front view of the coaxial 24 mm grip and 30 mm head with the head at X 40, Y 0, Z 20 mm](step-03.webp)

## 04. Combine the head and grip

With Grip selected, open Combine and add Stamp Head as the second target. Leave Keep source parts off and confirm. Rename the result Stamp Source. In Front view, check the shoulder meets the grip without a gap or a step.

![The Combine panel showing Grip as the first target and Stamp Head as the second target](step-04.webp)

## 05. Emboss the initials

In Isometric view, open Text Feature and select near the center of the flat top face. Enter MKR, choose Straight and Emboss, and set Text Height to 8 mm, Depth to 2 mm, and Angle to 0 degrees. Leave a visible margin around the text and between letters. Confirm the feature.

![Text Feature set to Straight Emboss with MKR, 8 mm Text Height, 2 mm Depth and 0 degree Angle](step-05.webp)

## 06. Mirror the entire stamp

Switch to Top view. Select Stamp Source and use Mirror Duplicate across the World YZ plane with Mirror weld off. Name the copy Mirrored Stamp and hide Stamp Source. In Top view, check that the reversed R is on the left and the M is on the right. For new initials, edit the lettering on the source and repeat the mirror.

![Mirror Duplicate with Stamp Source, World YZ plane, and Mirror weld off](step-06.webp)

## 07. Export just the mirrored stamp

Use File → Export STL. All visible models should show 1. Choose Download in browser and complete the export. In the slicer, place the flat grip end on the bed with the letters facing up. Use Arrange if the model is off the plate. View the shoulder and final letter layers before slicing for printing.

![The reversed stamp face, hidden Stamp Source and completed single STL export](step-07.webp)

## Check the sliced model and the impression

- The finished CAD targets are a 30 mm face diameter, a 24 mm grip diameter, a 20 mm exposed straight grip, a 3 mm by 3 mm shoulder, 2 mm of raised lettering, and a total height of 30 mm.
- The source tutorial reports a PLA slice with a 0.4 mm nozzle and 0.20 mm layers. In that preview, the top reached 30 mm, the three letters and the opening in the R were visible, and no support material was generated. Check these details with your own printer profile before printing.
- Use a flat scrap of soft clay for the first impression. Press straight down and lift without twisting. If the face leaves a circular outline, try less pressure. If both versions appear in the slicer, hide Stamp Source and export one visible body again.

Original tutorial by the Reactor 3D Team: [Design a 3D Printed Clay Stamp With Mirrored Text](https://reactor3d.xyz/en/tutorials/3d-printed-stamp-mirrored-text).

Explore more modeling tools and tutorials on the [Reactor 3D homepage](https://reactor3d.xyz/).

AI disclosure: An AI assistant adapted this article from the published Reactor 3D Team tutorial and its original modeling screenshots.

[Official STL download](https://api.reactor3d.xyz/tutorials/en/3d-printed-stamp-mirrored-text/resources/41bce68c-fb67-45eb-96b1-df5ce6adc3d2/download)

STL SHA-256: `14ae40330a7fc730b9d74e3691481d2392817e3c1d37bc658775f340dd4eb73f`.
