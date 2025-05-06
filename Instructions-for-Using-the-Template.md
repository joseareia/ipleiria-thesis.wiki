## Contents
1. [Files and Directories](#files-and-directories)
2. [Template Class Options](#template-class-options)
3. [Metadata Customisation](#metadata-customisation)
4. [Custom Commands](#custom-commands)
5. [Custom Chapter Insertion](#custom-chapter-insertion)

## Files and Directories
The template consists of several directories and files, including seven distinct directories and numerous files. The two most important files are `IPLeiriaMain.tex` and `IPLeiriaThesis.cls`. Below is a table outlining the different directories, along with a description of each and an indicator of whether you should modify the contents. A checkmark means the directory can be modified, while a hyphen means it should not be changed.

| Directory | Modifiable | Description |
|---|:---:|---|
| Bibliography | :white_check_mark: | This folder contains the bibliography file used to manage references throughout the document. |
| Chapters | :white_check_mark: | Individual chapters of the thesis are organised in this directory, making it easy to work on sections separately. |
| Code | :white_check_mark: | Code examples and relevant scripts are stored here, supporting the content of the thesis. |
| Configurations | - | All configuration files required for the template, such as layout and style settings, are placed in this directory. |
| Figures | :white_check_mark: | All figures and images referenced within the document are stored in this folder for easy access and management. |
| Matter | - | The front matter of the document, including the cover page, copyright statement, and glossary, is assembled in this directory. |
| Metadata | :white_check_mark: | This folder holds the metadata file, where key document details such as the author, title, and supervisor can be customised. |

It is crucial to note that the files are organised according to a specific naming convention, which must be **respected** and **maintained**. The naming convention consists of an ascending two-digit numeric value, followed by a hyphen, and then the file name in capital letters. The name should always aim to be a single word. If more than one word is necessary, they should be separated by a hyphen and capitalised.

>[!WARNING]
>The two files mentioned earlier, `IPLeiriaMain.tex` and `IPLeiriaThesis.cls`, should be used with caution. The main file, as the name suggests, is the master file where you will add the necessary chapters to be included in your work. The class file, on the other hand, requires even more caution, and it is not recommended to alter it.

## Template Class Options
The first thing you need to do is specify the options within the `IPLeiriaMain.tex` file. How do you do that? It's simple. On the very first line, you will find a `\documentclass` command that loads the custom class for this template. In this call, you can pass the options you need. The available options, presented in a key-argument style, are listed in  the table below.

| Options | Description |
|---|---|
| **school=OPT** <br> `estg`, `esecs`, `esslei`, `esad`, `estm` | **Choosing a school and its corresponding logo.** <br> ⇨ _Default:_ `school=estg` <br> _This option only modifies the school name and the corresponding logo._ |
| **language=OPT** <br> `portuguese`, `english` | **Language preference selection.** <br> ⇨ _Default:_ `language=english` |
| **chapterstyle=OPT** <br> `classic`, `modern`, `fancy` | **Selection of a cover design style.** <br> ⇨ _Default:_ `chapterstyle=classic` <br> _This option modifies the appearance of the chapter, including its title and numbering style._ |
| **coverstyle=OPT** <br> `classic`, `bw` | **Choosing a style for the chapter.** <br> ⇨ _Default:_ `coverstyle=bw` <br> `bw` ⇨ _Make the cover black and white._ <br> `classic` ⇨ _Put the cover on in the original red._ |
| **docstage=OPT** <br> `final`, `working` | **Choosing a stage for you document.** <br> ⇨ _Default:_ `docstage=final` <br> `final` ⇨ _Assumes this is the final version of the document._ <br> `working` ⇨ _It assumes the document is a work in progress (requires `\DocumentVersion{}`)._ |
| **media=OPT** <br> `paper`, `screen` | **Project media type.** <br> ⇨ _Default:_ `media=paper` <br> `paper` ⇨ _Blank pages will appear between sections._ <br> `screen` ⇨ _Blank pages will not appear between sections._ |
| **linkcolor=OPT** <br> `color` | **Main theme color.** <br> ⇨ _Default:_ `linkcolor=black` <br> _This option requires a valid color name. Refer to the `xcolor` [manual](https://mirrors.up.pt/pub/CTAN/macros/latex/contrib/xcolor/xcolor.pdf#subsection.4.2) to select a valid color._ |
| **bookprint=OPT** <br> `true`, `false` | **For book printing.** <br> ⇨ _Default:_ `bookprint=false` <br> _This option adds a binding margin on odd-numbered pages to allow for printing, as it increases the left margin._ |
| **aiack=OPT** <br> `true`, `false` | **AI acknowledgement print.** <br> ⇨ _Default:_ `aiack=true` <br> _This option adds a section intended for the user to insert their acknowledgement of AI usage._ |

>[!NOTE]
>Although the default option for `linkcolor` is `black`, it is **highly advisable** to use `red!45!black` instead.<br>
>The same applies to `coverstyle`, for which it is preferred to use the `classic` option.

## Metadata Customisation
While certain options, such as language and school, can be passed as arguments to the main class, other variables, like author and title, need to be manually defined. To accommodate a wide range of metadata options, a dedicated file is provided: `Metadata/Metadata.tex`. This file contains the metadata variables you can modify, with comments explaining each one and indicating whether it is mandatory for the document.

If you wish to omit a variable, simply comment it out. Below is a table listing all available metadata variables, their **GET** command (used to retrieve information automatically), and whether they are mandatory for the document.

| Variable | Macro Commands | Mandatory |
|---|---|:---:|
| Title | `\GetTitle` | :white_check_mark: |
| Subtitle | `\GetSubtitle` | :white_check_mark: |
| University | `\GetUniversity` | :white_check_mark: |
| School | `\GetSchool` | :white_check_mark: |
| Department | `\GetDepartment` | :white_check_mark: |
| Degree | `\GetDegree` | :white_check_mark: |
| Course | `\GetCourse` | - |
| Local and date | `\GetDate` | :white_check_mark: |
| Academic year | `\GetAcademicYear` | :white_check_mark: |
| Thesis type (<kbd>Dissertation, Project or Internship</kbd>) | `\GetThesisType` | :white_check_mark: |
| First author name | `\GetFirstAuthor` | :white_check_mark: |
| First author identification | `\GetFirstAuthorNumber` | :white_check_mark: |
| Second author name | `\GetSecondAuthor` | - |
| Second author identification | `\GetSecondAuthorNumber` | - |
| Third author name | `\GetThirdAuthor` | - |
| Third author identification | `\GetThirdAuthorNumber` | - |
| Supervisor name | `\GetSupervisor` | :white_check_mark: |
| Supervisor e-mail | `\GetSupervisorMail` | :white_check_mark: |
| Supervisor title and affiliation | `\GetSupervisorTitle` | :white_check_mark: |
| Co-supervisor name | `\GetCoSupervisor` | - |
| Co-supervisor e-mail | `\GetCoSupervisorMail` | - |
| Co-supervisor title and affiliation | `\GetCoSupervisorTitle` | - |
| Second co-supervisor name | `\GetSecCoSupervisor` | - |
| Second co-supervisor e-mail | `\GetSecCoSupervisorMail` | - |
| Second co-supervisor title and affiliation | `\GetSecCoSupervisorTitle` | - |

## Custom Commands
Within this template, some custom commands are also available for your use. For example, if you are writing your thesis and want to add a to-do note, you can easily insert a block with the option `todo`, as follows: `\begin{block}[todo]`. This will insert a to-do block with a style similar to Markdown. Other available options are: `tip`, `warning`, and `note`. **Below is a visual example in Markdown for the `note` option.**

>[!NOTE]
>This is a note block.

## Custom Chapter Insertion
As mentioned earlier, to use this template effectively, you need to complete three steps:

- Set the appropriate options in the document class (see [Template Class Options](#template-class-options)).
- Update the document metadata (see [Metadata Customisation](#metadata-customisation)).
- Create and import your custom chapters.

**To create and import a custom chapter, follow these steps:**
1. Create a TeX file in the **Chapters** directory, ensuring it follows the predefined naming convention.
2. Include the chapter in the main file using the command: `\include{CHAPTER_TITLE}`

And _voilà_, your first chapter is ready!