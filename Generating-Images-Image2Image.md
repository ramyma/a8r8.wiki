For most settings please also check [Text2Image](https://github.com/ramyma/a8r8/wiki/Generating-Images-Text2Image)

Workflow

Add an image:

First make sure that the Base Layer is selected, then:
* Drag&drop an image in
* Copy from a image editing software and paste it using the button at the top

![image](https://github.com/user-attachments/assets/c7ff215a-8f5b-454b-91ec-723051afa70f)

If you want to apply a mask, go to the Mask Layer and draw over whatever you want to change. Please note that if the Mask is too small, it may not be recognized. If you want to inpaint small objects, its generally recommended to upscale the image first, and then inpaint.
Check Keyboard shortcuts if you want to adjust your brush.

If you want, you can adjust the bounding box to be only on the masked region.

![image](https://github.com/user-attachments/assets/adf9cc0a-7168-4911-8294-ab218bb7b4ef)

Mask blur:

The mask is black and white, using mask blur you get a greyscale image. This helps with making the edges between the image and the inpainted more smooth. The value depends on how large the masked area is. If there is a visible edge, increase this value. If you are using higher denoising Strength, you want to increase this value. You want to decrease the value if you are inpainting smaller areas. 


![image](https://github.com/user-attachments/assets/ddf7d4f4-0bd8-44e7-863f-d0528786ecaf)

Denosing Strength:


This value adds a certain amount of noise depending on how high the value is. 

To fix seams or do some minor changes a value of around 0.2 is good.

If you want to change something a little bit, set it to 0.6

If you want a major change you may need to go up as high as 0.9

Whenever you are inpainting you will have to play with this value a lot. 

AI will always change whatever is there, so it may be better to photoshop a hat in, or paint one, instead of masking a tree and hoping it turns into a hat.
