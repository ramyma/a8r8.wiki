Please check https://github.com/ramyma/a8r8/wiki/Generating-Images-Text2Image and https://github.com/ramyma/a8r8/wiki/Generating-Images-Image2Image for basic settings.

Controlnet and IPAdapter are currently only available for SD1.5, SDXL and Pony

![image](https://github.com/user-attachments/assets/dafe9479-3333-4b2d-8ced-d4d8f20a7348)


Select the first controlnet layer and add an image in the controlnet reference image box.

Turn on override Base Layer if you want to use the reference image. If this is not selected, it will use the current base layer image. 

Select your Controlnet Model and make sure it is for your current Model type, so SDXL controlnets for SDXL and Pony models. 

Select the Preprocessor that matches your Controlnet Model. 

If you are a beginner here are 2 combinations that are recommended:

SDXL_canny Controlnet + CannyEdgePreprocessor 

SDXL_scribble + ScribblePreprocessor

Controlnet Weight:

Defines how strong the effect of the controlnet will be. For Canny I would recommend 0.85, for scribble a value of 0.7 should work.

Guidance Start/End: 

Defines when the controlnet starts or ends to be applied. At 0 it happens at the first step.



***
![image](https://github.com/user-attachments/assets/e46a4f3a-9f7b-45c3-bae7-e3b8e4d2a7b1)

IP Adapter:

Turn this on, to change to IP Adapter mode.


IP Adapter Model: 

Download the models and place them in the appropriate folder for your UI. [IPAdapter Page with Models](https://github.com/cubiq/ComfyUI_IPAdapter_plus?tab=readme-ov-file#installation)

You can then select them here. Generally either Standard or Plus/Plus-Face are recommended.


Weight Type:

Linear works well for many things, however if you scroll down there is also style transfer and compositions transfer which work well for these two aspects.


IP Adapter Weight:

Usually values around 0.5 are good.


***

You can apply a mask with your controlnet so it only gets applied to part of the image. 




