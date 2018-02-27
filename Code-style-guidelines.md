# General stuff

  - prefer 4 space indentation
  - prefer `snake_case` 
  - use standard header for new files, see below

# Using code styles provided in the repository

If you are a happy user of [CLion](https://www.jetbrains.com/clion/) you can just open the existing project cloned from this repo. Settings must be applied automatically. To double check this go to Settings (File->Settings OR `ctrl+alt+s`) and navigate to Editor/Code Style:

![code_style_template_0.png](images/clion_code_template_0.png)

and make sure that highlighted values are correct i.e. _Scheme_ = __Project__ and _Line separator_ = __Unix__

Next navigate to Editor/File and code templates:

![code_style_template.png](images/clion_code_template.png)

and make sure its similar to what you see on the picture above.

To contribute a code style just change these settings and make a Pull Request. Here is a reference on how to use templates in CLion products: [configuring code style](https://www.jetbrains.com/help/clion/2017.1/configuring-code-style.html)

# Setting up Live template in CLion

One can define live templates to speed up coding in CLion (as well as any IntelliJ based product). Here is a small guide on how to add _Copyright_ live template:

Bring up Settings dialog (`ctrl+alt+s`) and navigate to Editor/Live templates:

![clion_live_templates](images/clion_live_template.png)

In the right panel do the following:
  1. Expand C/C++ and a new template (`alt+insert`)
  2. Define _Abbreviation_ and _Description_, in our example above it is __copy__ and __copyright__
  3. Define desired template following this [guide](https://www.jetbrains.com/help/clion/2017.1/creating-and-editing-live-templates.html)
  4. Define variables' values, existing variables are described in this [guide](https://www.jetbrains.com/help/clion/2017.1/creating-and-editing-template-variables.html)
  5. Define scope (in our case any place in C/C++)

Now open any C++ header/source file type _copy_ and press `Tab`, copy will be substituted with the template:

![clion_live_templates_1](images/clion_live_template_1.png)

CLion will ask to redefine variables' values if default are good just proceed pressing `Enter`.

# Clean code guidelines:

* standard naming patterns (for-loop): `for(size_t i = 0, size = ...; i < size; ++i)`
* Avoid: 
  - nested ifs, 
  - huge switches, 
  - incomplete variable names; 
* each method does exactly one thing; 
* extract general purpose classes; 
* execution pattern: create than execute; 
* each class in its own header+source (export as few as needed by the user)
* Eliminate dead code 
 - alway# Clean code guidelines:

* standard naming patterns (for-loop): `for(size_t i = 0, size = ...; i < size; ++i)`
* Avoid: 
  - nested ifs, 
  - huge switches, 
  - incomplete variable names; 
* each method does exactly one thing; 
* extract general purpose classes; 
* execution pattern: create than execute; 
* each class in its own header+source (export as few as needed by the user)
* Eliminate dead code 
 - always true/false; 
 - fixed value params 
 - Etc
* Use integral types to calculate time

## 5 minutes inspiring video
[![5 minutes inspiring video](http://img.youtube.com/vi/zUVQhcu32rg/0.jpg)](https://www.youtube.com/watch?v=zUVQhcu32rg)

