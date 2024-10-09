![image](https://github.com/user-attachments/assets/dc054192-c2a4-4259-8998-af87a5c4728a)

![image](https://github.com/user-attachments/assets/be326b2a-6878-4fbd-aa31-b6cd02f8975c)

Model:

Currently Fully Supported Models: SD1.5, SD2.1, SDXL, Pony, Flux

SDXL, Pony, Flux will be automatically sorted into categories, based on name (including folder names). 
Other Models can do not have a dedicated Workflow, so might not work fully.

VAE:

For Flux: ae.sft

For SDXL: automatic OR sdxl.vae.safetensors

For SD1.5: automatic OR rmada-cold-vae


Clip Encoders:

These only appear for Flux. 

One should be Vit-L-14, the other t5-v1_1-xxl


Clip Skip:

Only applies to SDXL, Pony and SD1.5

Keep this at 1 unless the model tells you to change it.

![image](https://github.com/user-attachments/assets/4831edff-fa27-4881-8b53-34550a5ebd39)

Enter your prompt here. Depending on your model you may need to adjust your prompt. Flux likes long prompts with a lot of words, while pony prefers tags, like on danbooru sites. 

To add a lora, simply type /lora or /embeddings and a list of all your loras will be displayed. The ":1" at the end indicates the strength of the Lora, most loras will list the recommended strength.

The negative prompt only applies to SDXL, Pony and SD1.5
Be aware that typing "Bad hands" might be interpreted as "Bad" and "Hands" so you may make hands worse.


Regional Prompts are covered here: LINKS


![image](https://github.com/user-attachments/assets/09d8441b-96c2-4b5f-88a7-c73d9c76230b)


Samplers and Schedulers:

There is a lot of discussion regarding best Samplers/Schedulers, here are recommendations but feel free to try around. You may also use whatever the model author recommends.

For SDXL, Pony and SD1.5 use dpmpp_2m_sde_gpu together with karras scheduler

For Flux use euler and simple, unless you want drawn images, then ddim and ddim uniform


Steps:

For most Flux SDXL, Pony and SD1.5 models usually 20-50 steps is good. 

SDXLTurbo, Lightning need around 10-15 steps

Flux.schnell needs only 4


CFG Scale:

Again, there are a lot of opinions on CFG, here are some values that will be fine

SD1.5 - 7

SDXL, Pony - 4

SDXLTurbo, Lightning - 3

Flux - 1 (if you increase higher numbers gens take longer)


![image](https://github.com/user-attachments/assets/a15e4610-c724-4ac0-b1f4-c7cbc9afe1fe)

Flux Guidance:

Also known as Distilled CFG in Forge. 

For realistic images 3-4 is generally good

For more cartoony images 2-3 might better


![image](https://github.com/user-attachments/assets/8b8fdd5c-7404-4133-b8d2-ace611ea8299)

Split Render:

Injects noise after the render has already started, can greatly improve fidelity of images. 

Split Ratio is good at 0.55

Noise Injection Strength, values between 2-5 are good


Skimmed CFG:

Experimental feature, use at your own risk https://github.com/Extraltodeus/Skimmed_CFG

![image](https://github.com/user-attachments/assets/80bbf382-c053-488c-9fca-68a8a49459fb)


Width/Height:

SD1.5 - Default 512x512 -> max without artifacts 768x768

SDXL, Pony and Flux - Default 1024x1024 -> max without artifacts 1536x1536

-> Regardless of value used it will always resize at least one side to reach that value. So 384x512 would automatically scaled to 768x1024

If you want to generate larger images, please use the scale below instead and an upscaler, to avoid artifacts.


![image](https://github.com/user-attachments/assets/7e2f6b7e-5237-497f-bb19-7c81c3121b76)

Upscaler appears if Scale slider is on a value other than 1. 

Recommeded Upscalers:

For realistic images of people: 4x-Ultrasharp

For realistic images of things: RealESRGAN_x4_plus

For Anime images: RealESGRAN_x4_plus_anime


Second Pass Denoising:

Determines how many additional steps will be run after the upscaling is done to reduce noise. 


Use Scaled Dimensions: 

This means that the final image will be the size that you have underneath Scale

![image](https://github.com/user-attachments/assets/5e80c74a-7230-4631-90b7-bdf2775ad3cd)

Seed:

For a random seed set this to -1, alternatively if you set a number it will use that number and then generate a random seed afterwards. If turn on the lock, you get the same seed every gen. This can be useful for comparisons. 


Batch Size:

The amount of images generated in one go. 



