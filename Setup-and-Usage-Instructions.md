## Contents
1. [Dependencies](#dependencies)
    1. [Fonts](#fonts)
    2. [Tools](#tools)
2. [Using a Remote Web Service](#using-a-remote-web-service)
    1. [How to Use Them](#how-to-use-them)
3. [Using a Local Service](#using-a-local-service)
    1. [Option 1: Compile Locally](#option-1-compile-locally)
    2. [Option 2: VSCode LaTeX Workshop with DevContainer](#option-2-vscode-latex-workshop-with-devcontainer)
    3. [Option 3: GitHub Codespaces](#option-3-github-codespaces)

## Dependencies
To use this template locally, ensure the following dependencies are installed to guarantee a smooth and hassle-free experience when using the template:

### Fonts
- **Lato Font**: Required for document styling.
    - On Debian-based systems, install with: `sudo apt install fonts-lato`.
    - On macOS, install with: `brew install --cask font-lato`.
    - Alternatively, download it directly from [Google Fonts](https://fonts.google.com/specimen/Lato?query=lato).

- **Texgyre Fonts**: Essential for specific font styles.
    - On Debian-based systems, install with: `sudo apt install fonts-texgyre`.
    - On macOS the font is usually installed if [MacTeX](https://www.tug.org/mactex/) is present. 

>[!warning]
> A common issue is that fonts are not detected during compilation, meaning `latexmk` fails to find them and interrupts the process.
> To resolve this, run: `cp /usr/local/texlive/<CHANGE_TO_THE_YEAR_INSTALLED>/texmf-dist/fonts/opentype/public/tex-gyre/* ~/Library/Fonts/`.

### Tools
- **Rubber** and **inotify-tools**: Needed for automated compilation. Install with: `sudo apt install rubber inotify-tools`
- **Make**: Required to run the build scripts. Install with: `sudo apt install make`
- **Latexmk**: Used for automated compilation and argument parsing. Install with: `sudo apt install perl latexmk`

## Using a Remote Web Service
The easiest and fastest way to use this template is through a remote web service. These platforms are user-friendly and eliminate the need to install any dependencies, making it simple to get started with this or any other LaTeX template. You can choose between the following services:

1. [Overleaf](https://www.overleaf.com/?r=f5160636&rm=d&rs=b): A cloud-based collaborative LaTeX editor that is easy to use and packed with features. Overleaf provides a version history, allowing you to track changes and revert if needed. You can easily insert images, equations, bibliographies, and more. I highly recommend [Overleaf](https://www.overleaf.com/?r=f5160636&rm=d&rs=b).
2. [Papeeria](https://papeeria.com/): A LaTeX and Markdown environment that supports real-time collaboration with others.

### How to Use Them
1. Create an account on your chosen platform.
2. Download this project’s ZIP file from [the releases page](https://github.com/joseareia/ipleiria-thesis/releases).
3. Upload the ZIP file to the web application, and you're ready to start!

>[!TIP]
>If you use Overleaf, you can skip the steps above! This template is already published among the official templates. Start your project directly by accessing it [here](https://www.overleaf.com/latex/templates/unofficial-polytechnic-university-of-leiria-estg-thesis-slash-report-template/tqgbrncfhwgt).

## Using a Local Service

If you prefer working locally, this template has you covered. There are two approaches you can take:

1. **Compile the project independently** using LaTeX tools.
2. Use **VSCode with LaTeX Workshop** and a **DevContainer** configuration (Docker).

### Option 1: Compile Locally

To compile the project, you first need to install LaTeX on your system. Here’s how:

- For Linux and Windows, install [TeX Live](https://www.tug.org/texlive/) or [MikTeX](https://miktex.org/).
- For macOS, install [MacTeX](https://www.tug.org/mactex/).

Once LaTeX is installed, you can compile the template using the following methods with the provided `Makefile`:

- To compile the project with `latexmk` (default option), run: `make`.
- To compile the project with `rubber`, run: `make TOOL=rubber`.
- To clean the directory for both compilation tools, run: `make clean`. However, if you want to use the specific clean process for each compilation tool, you can also run: `make TOOL=latexmk clean` or `make TOOL=rubber clean`.

Please note that the `.latexmk` configuration file is already set up and should not be modified.

For further details on the choice of `rubber`, please refer to [this issue](https://github.com/joseareia/ipleiria-thesis/issues/3#issuecomment-2463429883).

>[!WARNING]
>While **this template was developed under TeX Live 2024**, the [current version](https://github.com/joseareia/ipleiria-thesis/releases/latest) can compile with both TeX Live 2022 and 2023. However, we recommend updating to the 2024 version for smoother usage. Additionally, **installing TeX Live on a local machine may take up to 30 minutes.**

### Option 2: VSCode LaTeX Workshop with DevContainer

For a more streamlined development experience, you can use **VSCode's DevContainer** feature, which sets up a Docker-based environment with all the necessary LaTeX tools pre-installed. Here’s how to get started:

1. Install [Docker](https://docs.docker.com/engine/install/) and [VSCode](https://code.visualstudio.com/download).
2. Open this project’s directory in VSCode.
3. Install the **Remote Development** extension pack from the VSCode Extensions panel.
4. Press `Ctrl+Shift+P` and run the command `Dev Container: Open Folder in Container`.
5. Open `IPLeiriaMain.tex`, click the TeX icon in the sidebar, and select `Build LaTeX Project`.

### Option 3: GitHub Codespaces

If you have access to **GitHub Codespaces**, you can work on the LaTeX document directly in a browser without installing anything on your computer. Simply:

1. Go to the repository’s Code drop-down.
2. Select **Codespaces** and click the `+` button to create a new codespace.



