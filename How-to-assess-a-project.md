# How to assess a project
## Introduction
Project evaluation is possible throughout the _project upload_ subproblem type. As well as _code multiple languages_ subproblem it can be added to a specific task. It manages the same parameters such as time limit, memory limit, and output limit. Additionally, the grader tab allows to create the subproblem _run file_ dynamically.

Project upload is supported for the following languages:
* **Java**
* **C/C++**
* **Python**

Do not forget to select the *multiple_languages* container to be capable to judge projects with the languages mentioned above.

## Upload a project

A *.zip*, *.tar.gz* or *.tar.bz2* file must be submitted to assess a project and depending on the selected language there is a convention to submit a project onto the platform, these conventions are described for each language bellow:

### Java
Submissions for projects written in Java are supported for _1.8 JDK_ versions. To submit a Java project, the _zip_ or _tar_ file containing a _src_ folder and a _lib_ folder must be provided.

* **src:** this is the folder where **all** the written code must be located, this includes a _Main.java_ file which starts the program execution.

* **lib:** this is the folder where **all** the dependencies used must be located, this includes _.jar_ files and _.class_ files.

**Note:** Now you can compress a folder containing the _src_ and _lib_ folders, also, you can select _src_ and _lib_ folders and compress them into a _.zip_ _.tar_ file. See the picture below and download the [Java example](assets/project_examples/java_example.zip) for a better understanding. Both ways are accepted.

![](assets/images/How_to_asses_a_project_Java.png)

### C/C++

GCC and G++ 4.8.5 are already installed. To submit a C/C++ project, a _zip_ file must be provided. This _zip_ file must contain the source code and dependencies or  a single folder with source code and dependencies inside, in the way the user likes, thus, a **Makefile** ( Go to [How to create a Makefile](https://github.com/JuezUN/INGInious/wiki/How-to-create-a-Makefile)) has to be submitted within the _zip_ file. The _makefile_ is in charge of compiling the project and execute it.

Download and see the [C++ example](assets/project_examples/cpp_example.zip) for a better understanding.

### Python 3

The only requirement is having a `main.py` script which would be the entry-point for the application. You can include as many folders and sub-folders as you need. However, that the `main.py` script must be put in the root of the compressed file, or inside a unique folder of the compressed file.

[Python3 zip example](assets/project_examples/Python3.zip)

Remember that the _zip_ file must contain directly the _main.py_ file, or a single folder with the _main.py_ file inside. That is to say that you have to be careful when you are compressing the folder. Be sure to compress the **files inside the folder** or **the folder** so that when INGInious decompress the file the file it has access to the elements of the project in both cases.

##### Correct ways

![](assets/images/How_to_assess_a_projecto_python.png)