Be sure to check [Creating](https://github.com/kiq005/Modular-Assistant-Program/wiki/Creating) page first.

## Creating **Modules** with Python:
- Create a `.py` file in the `src/Python` folder. Each file represent a Python Module.
- The **Manager** interact with 3 functions:
    - `def loop()`, that is called at every module loop.
    - `def input(inp)`, called when a input is passed. Must return a String (return "", when the module can't handle the input).
    - `def destroy()`, called to destroy the module.
- You don't need to declare all the functions, only the ones that you will use.
- You can also declare any other function, class, or use any Python recurse that you want, there is no limits.
- To use the module, you just have to pass it to the manager, with the name of the file (**without .py**).
```C++
manager.addModule<PythonModule>("filename");
```

## Example
A example module comes with MAP.
The Python code in `p_pytest.py` is:
```Python
def loop():
    print 'Fuction for a looping module!'

def input(inp):
    inp = inp.lower();
    if inp == "is python there?":
        return "Function for the input module!"
    return ""

def destroy():
    print "Function to destroy the module!"
```
We add it to the Manager:
```C
manager.addModule<PythonModule>("p_module1").setLoopTime(2 SECONDS);
```
In this way, our module sends 'Fuction for a looping module!' every 2 seconds, and also answer "Function for the input module!" when you ask "is python there?".
