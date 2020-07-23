The original book code is written in Python 2, whereas Jupyter notebook will be running Python 3. Some common issues are:

* `print` statements not compiling, since Python 3 expects brackets around what is being printed and Python 2 does not
* `time.clock()` - this has been deprecated and `time.perf_counter()` is now used instead

#### Undeclared variables

In addition, many code segments in the book are written under the assumption that certain variables have been declared earlier. If these variables are never actually declared, Jupyter notebook will throw an error, stating that the variable was not found. In these cases, please do one of the following:

* Initialise the undeclared variables before the code segment
* Turn the code segment into a function which accepts the undeclared variables as parameters
* Convert the Code cells into `Raw NBConvert Form`, using the dropdown list of formats in the toolbar (which should say 'Code' for a code segment). This should only be done if the aforementioned alternatives are not easy to implement, since using `Raw NBConvert Form` reduces the interactivity of the Jupyter notebook