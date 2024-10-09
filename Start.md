### Running

#### One-Click Windows WSL2

1. Make sure you followed the [installation steps](#windows-wsl2-recommended)
2. Go to the installation folder
3. Run `run-windows-wsl.bat`
4. Run your stable diffusion backend (Forge/A1111/Comfy)
5. Open [http://localhost:4000](http://localhost:4000) in your browser



>**NOTE**:
You might need to change your firewall settings to allow WSL to connect to the host machine correctly.
Please open an issue if you're having trouble connecting the application to your backend of choice.

&nbsp;

#### Docker

On Windows you can run `run-docker.ps1` in a powershell window

_Or_

Run `docker compose up`

&nbsp;

Point your browser to [http://localhost:4000](http://localhost:4000), it's preferred to use a chromium based browser (Brave, Chromium, Chrome)

&nbsp;
&nbsp;

#### Windows (EXPERIMENTAL / BROKEN)

1. Run `run.ps1` in a powershell window

Keep in mind this hasn't been tested, please report any issues [here](https://github.com/ramyma/a8r8/discussions/5)

Update: one of the dependencies doesn't work with Windows at the moment, so it won't run successfully

&nbsp;

#### Linux (Debian based)

Run `./run.sh` or `./run-packaged.sh` if you used the package installation

&nbsp;

### Updating

#### One-Click Windows WSL2

1. Run `update-windows-wsl.bat`

#### Docker

On Windows you can run `install-docker.ps1` in a powershell window

Or

1. Run `git pull`
2. Run `docker compose build`

#### Windows (EXPERIMENTAL / BROKEN)

1. Run `install.ps1` in a powershell window
2. Keep in mind this hasn't been tested, please report any issues [here](https://github.com/ramyma/a8r8/discussions/5)

Update: one of the dependencies doesn't work with Windows at the moment, so it won't run successfully

&nbsp;

#### Mac & Linux (Debian based)

Run `./update.sh` or `./update-packaged.sh` if you used the package installation.

&nbsp;
&nbsp;
