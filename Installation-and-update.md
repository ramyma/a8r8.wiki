Install [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge?tab=readme-ov-file#installing-forge) and/or[Automatic1111 webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui#installation-and-running) and/or [ComfyUI](https://github.com/comfyanonymous/ComfyUI) if you haven't yet
    Download latest One-Click Installer from [latest release](https://github.com/ramyma/a8r8/releases/latest)
    Unzip the downloaded archive
    Run .\one-click-installer-wsl.bat
    Set the WSL user name and password if it's your first time using it. Make sure you remember the password you entered
    To start the application open run-windows-wsl.bat
    Start the SD backend of your choice
        Forge/Automatic1111 webui and make sure to add --api --listen to COMMANDLINE_ARGS under webui-user.sh or webui-user.bat [depending on the operating system](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Command-Line-Arguments-and-Settings#webui-user)
        [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
            Install [A8R8 supporting nodes](https://github.com/ramyma/A8R8_ComfyUI_nodes)
            Add --preview-method auto --listen to the run command, ex: python main.py --preview-method auto --listen --max-upload-size 500
            Install https://github.com/ssitu/ComfyUI_UltimateSDUpscale
            Install https://github.com/Fannovel16/comfyui_controlnet_aux
            Install https://github.com/Kosinkadink/ComfyUI-Advanced-ControlNet
            Install https://github.com/Acly/comfyui-inpaint-nodes and follow steps on to download required models
            Install https://github.com/cubiq/ComfyUI_IPAdapter_plus and follow steps on to download required models