![image](https://github.com/user-attachments/assets/dc054192-c2a4-4259-8998-af87a5c4728a)
![image](https://github.com/user-attachments/assets/be326b2a-6878-4fbd-aa31-b6cd02f8975c)

1. Model
Currently Fully Supported Models: SD1.5, SD2.1, SDXL, Pony, Flux
SDXL, Pony, Flux will be automatically sorted into categories, based on name (including folder names). 
Other Models can do not have a dedicated Workflow, so might not work fully.

2. VAE
For Flux: ae.sft
For SDXL: automatic OR sdxl.vae.safetensors
For SD1.5: automatic OR rmada-cold-vae

3/4. Clip Encoders
These only appear for Flux. 
One should be Vit-L-14, the other t5-v1_1-xxl

5. Clip Skip
Only applies to SDXL, Pony and SD1.5
Keep this at 1 unless the model tells you to change it.

![image](https://github.com/user-attachments/assets/4831edff-fa27-4881-8b53-34550a5ebd39)

Enter your prompt here. Depending on your model you may need to adjust your prompt. Flux likes long prompts with a lot of words, while pony prefers tags, like on danbooru sites. 
To add a lora, simply type /lora or /embeddings and a list of all your loras will be displayed. The ":1" at the end indicates the strength of the Lora, most loras will list the recommended strength.

The negative prompt only applies to SDXL, Pony and SD1.5
Be aware that typing "Bad hands" might be interpreted as "Bad" and "Hands" so you may make hands worse.

Regional Prompts are covered here: LINKS

![image](https://github.com/user-attachments/assets/09d8441b-96c2-4b5f-88a7-c73d9c76230b)

Samplers and Schedulers
There is a lot of discussion regarding best Samplers/Schedulers, here are recommendations but feel free to try around. You may also use whatever the model author recommends.
For SDXL, Pony and SD1.5 use dpmpp_2m_sde_gpu together with karras scheduler
For Flux use euler and simple, unless you want drawn images, then ddim and ddim uniform


