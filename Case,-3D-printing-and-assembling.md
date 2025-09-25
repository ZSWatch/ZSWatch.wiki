# Case, 3D printing and assembling

> [!CAUTION]
> The magnetic dock connector and cable are custom and cannot be bought online. I may be able to ship you a pair however.
> To use the PCB without this connector a low profile pin header can be used.
> Remember to manually modify the bottom case part according to dimensions of the pin header.
> - If you find a good low profile pin header let me know and I'll update the documentation and CAD to work with it.

> [!WARNING]
> - Carefully read through and make sure you understand before starting.
> - Don't use too much force, but some may be needed. Be smart and apply force on safe locations.
> - The screen is the most fragile part, the rest can stand quite a bit.

> [!NOTE]
> Those instructions are work in progress and not finished.
> Please suggest improvements.

All CAD and .STL files can be found [here](https://github.com/zswatch/ZSWatch-HW/tree/main/cad/case)

## What's needed

- 4x M2 threaded inserts [For example](https://www.amazon.se/gp/product/B0BG16KFTM/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&th=1)
- 4x M2 screws [For example](https://www.amazon.se/gp/product/B09PDPGYWC/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&th=1)
- Soldering iron
- Tweezer
- Sharp knife (to clean off supports)


## 3D printing settings

* 4 perimieters
* 0.2 mm layer height
* No supports unless specified below

## What to print

1x top_3d_print or top_3d_print_no_support<br>
1x bottom<br>
1x inner_holder_supports<br>
4x button<br>
2x button_inner<br>
2x button_inner_angled<br>

## Print orientation
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/f6d6aee6-fd94-4ec6-8299-2e1444c1a03b" width="65%">
</p>

### Case variant with supports

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/300fc017-3bcd-4bd5-a2a8-83c5b7bed864" width="65%">
</p>

## Post processing

> [!NOTE]
> This part may/should be redesigned to not require post processing.

Right image is the model without supports added, the goal is to remove the supports from the left one after print so it matches the right image.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/dffc505c-586d-4c08-ba88-a72bd538c356" width="65%">
</p>

Remove this small edge manually after printing.
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/188048b0-eaaa-4889-a3e8-d071d43a24ee" width="65%">
</p>

> [!WARNING]
> - Before assembling make sure that the display fits easily in the hole in the top case part. The display shall sink down into the big hole.
> - Make sure that the top part and bottom parts fit together.
> - Make sure PCB dock connector goes through the hole in the bottom part easily.
> - Make sure M2 screws fit through the holes on the bottom part. If not use a 2 mm drill to make the holes slighty larger.

> [!IMPORTANT]
> - If some steps above fails, either use a tool to make more room in the 3D print or adjust your printing settings and tolerances.

# Preparing the PCB
> [!NOTE]
> Start with soldering the dock connector. If you have the magnetic one, be careful which orientation it's soldered on.
> See this image for the expected orientation when the cable is connected to the dock connector.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/9b7303f7-97cf-406f-b200-1362bdf82859" width="33%">
</p>

> [!NOTE]
> Cut the vibration motor wires shorter as in the image. Prepare the wires for soldering by using  wire stripper.
> Finish by soldering on the vibration motor.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/13679003-b4cb-4024-8822-dda38b3d4258" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/ed99ef53-0f88-462d-a142-0f5b86a17bf0" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/87d1f006-41d1-41ef-8dbf-9ec892d63016" width="32%">
</p>

## Putting together the inner watch parts.

> [!NOTE]
> Start with **carefully** plugging in the display. Then the Battery. And last put the 3D printed inner_holder part.
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/cf88dab5-12df-45c6-9f73-0f4af12a89a9" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/db5df24d-e361-4f88-bb98-ffbbe0216aca" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/e2229c95-7e12-423c-94f1-f3f7326f9ef0" width="32%">
</p>

> [!NOTE]
> Next fit in the battery and carefully fold over the display.
> When done you should have what from now on will be referred to as "**The Sandwich**"
> Make sure the sandwich fits tightly together. No gaps above the buttons etc. See last image.
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/8506c246-f77c-4349-a053-c72de649baae" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/eaa7dedb-c629-4167-945b-08cbce4effe3" width="32%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/0a1beb6c-97d3-4337-9b4c-713c5cac2773" width="32%">
</p>


## Mounting
Below follows the steps in order to mount ZSWatch.

> [!NOTE]
> - Insert the M2 threaded inserts using soldering iron.
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/d5569e75-e883-4611-a051-319512e1df95" width="50%">
</p>

### Buttons

Either use just the inner part if you prefer, meaning you skip glueing on the outer button part or
glue the button parts togther using super glue.<br>
Take note of which side of the case the `button_inner` and `button_innner_angled` are at. Note the small cutout at the antenna.

> [!NOTE]
> Don't mount PCB yet, below image just for understanding of orientation.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/4ab73a47-065a-40e7-8ade-706522662aa7" width="49%">
</p>

> [!NOTE]
> Now you should have something looking like this.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/58eceb44-b2af-4c7b-8216-0372d13a1d7c" width="60%">
</p>

> [!NOTE]
> - Make sure the sandwich is sitting tight together.
> - Take the antenna side and put the into the case first.
> - Make sure display and antenna came down into the case nicely.
> - Now take the other side and carefully push it down (keep some slight force towards the antenna side).
> - You may need to pull slightly in the buttons in order to get the display to come down.
> - Finally pull off the glue protector on the vibration motor and push it down.
<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/ffd8c895-bcbb-4687-93dd-4075405c556e" width="49%">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/b2f4a399-16ee-4937-9c59-65fea9028b24" width="49%">
</p>

> [!NOTE]
> - You may need to fiddle a bit until you get the PCB and everything perfectly aligned with the bottom.
> - Use a tweezer in case the PCB and buttons come out of the inner_holder part to get it back into it.
> - Remember it's important that the PCB really comes down and aligns with the the bottom.
> - Once you got it perfectly aligned, **always** keep a tweezer or similar to keep constant pressure on the PCB, so it won't come up again.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/7b7acd54-4483-4e9b-826e-86f3a299bb8c" width="70%">
</p>

> [!NOTE]
> - Now while keeping contant pressure on the PCB put on the bottom part.
> - Keep using thr tweezer through the hole in the bottom to keep constant pressure.
> - Carefully press down the bottom.
> - Once the bottom is in. Keep pressure on it and screw in the 4 screws.

<p float="left">
<img src="https://github.com/zswatch/ZSWatch/assets/4318648/12365f77-a0d4-4c18-a12b-57e7bc2f9bd7" width="70%">
</p>
