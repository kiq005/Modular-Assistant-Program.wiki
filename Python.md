Be sure to check [Creating](https://github.com/kiq005/Modular-Assistant-Program/wiki/Creating) page first.

## Creating **Loop Modules** with Python:
- Create a `.py` file in the `src/Python` folder.
    - Create a function that the module will execute.
        - The function receive no arguments.
        - The function doesn't return anything.
    - If is necessary, create a destroy function to the module.
- Open the file `src/MBS/m_python_test.h`
    - Add `PythonLoopModule(Name, File, Function)`
        - `Name` is the name of the module.
        - `File` is a string with the file name in `src/Python` (without '.py').
        - `Function` is a string with the function to call in the file.
    - If the module has a destroy function, add `PythonDestroy(Name, File, DestroyFunction)`


## Creating **Input Modules** with Python:
- Create a `.py` file in the `src/Python` folder.
    - Create a function that the module will execute.
        - The function receive one `(char*)`(or Python String) argument.
        - The function **must return a String**(at least `""` if the module won't output with the given input).
    - If is necessary, create a destroy function to the module.
- Open the file `src/MBS/m_python_test.h`
    - Add `PythonInputModule(Name, File, Function)`
        - `Name` is the name of the module.
        - `File` is a string with the file name in `src/Python` (without '.py').
        - `Function` is a string with the function to call in the file.
    - If the module has a destroy function, add `PythonDestroy(Name, File, DestroyFunction)`

## Example
A example module comes with MAP. The `m_python_test.h` has:
```C
PythonLoopModule(PythonModule, "p_pytest", "loop");
PythonInputModule(PythonInput, "p_pytest", "output");

PythonDestroy(PythonInput, "p_pytest", "test_destroy");
```
That create two modules: `PythonModule` and `PythonInput`(That has a destructor).
The Python code in `p_pytest.py` is:
```Python
def output(inp):
    inp = inp.lower();
    if inp == "is python there?":
        return "Python here!"
    return ""

def loop():
    print 'Here is python code!'

def test_destroy():
    print "Good bye from Python!"
```
In this way, `PythonModule` sends 'Here is python code!' every loop, and `PythonInput` answer "Python here!" when you ask "is python there?". To test the modules, you first have to include them in the Manager:
- Open `map.cpp`
- Include the lines:
```C
manager.addModule<PythonModule>().setLoopTime(2 SECONDS);
manager.addModule<PythonInput>();
```

