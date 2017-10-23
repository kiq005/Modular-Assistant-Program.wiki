#Creating Modules and Components
First, before creating any new Module or Component, check if it is really new, that is, if there is no standard module that does exactly the same thing as the "new" module or component. If there is, please, consider modding a existent module, than creating a new one.

Is really simple to create a new module. You can choose either [C++](https://github.com/kiq005/Modular-Assistant-Program/wiki/Cpp) or [Python](https://github.com/kiq005/Modular-Assistant-Program/wiki/Python) to do so. Be aware that the interface to access modules is really simple, to keep all modules working, uncommitted from any other module or component. Here is simple rules to help you creating a great module or interface:

* No module should be dependent on another module or component, and vice-versa.
    * If your module depends on another module, it may be a extension than a new module.
    * Every component interact in the same way, in this way, you don't need to care about how a component will handle the module I/O.
* Prioritize performance.
    * There may be hundreds of modules working at the same time.
    * You can use `start_clock` and `end_and_show` to check the performance of a code. (See the MBS.h > `input_thread()`)
    * If your module is too complex, try using C++ over Python.
* The interaction with the module or component must be as simple as possible, but the complexity of the module or component itself may be huge.
    * Remember, prioritize performance.
    * The simplicity of the modules and components interactions guarantee that they stay working independently of the advances on MAP or any other module or component.
* Let the user customize
    * If the interaction to customize the module or component is simple, let the user do it!
* If you can avoid using Internet, avoid.
    * Again, Prioritize performance.
    * Internet connections may be slow, and can compromise other modules, then, if you use Internet on your module or interface, see [how to not interrupt other modules](https://github.com/kiq005/Modular-Assistant-Program/wiki/Creating#how-to-not-interrupt-other-modules).
* Avoid using a lot of memory
    * MAP stay in a loop with a lot of programs, be careful with the memory.
    * You can use files whenever you need

### How to not interrupt other modules
* Downgrade priority
* Threads
* Use files

## Coding
When creating a module, there is some methods that you may be aware:
```C
/* Input function, return a output for a given input.
 * Shall be overridden by input modules.
 */
virtual std::string input(std::string inp){
	(void)inp;
	return "";
}
```
```C
/* Loop function. Shall be overridden by loop modules.*/
virtual void loop(){return;}
```
```C
/* Send a message to the output component */
inline void output(std::string msg){
	outputComponent->output(msg);
}
```
```C
/* Define the module as inactive, and let the Manager destroy it in
 * the next loop cycle. It can be overriden if the module have to finalize
 * anything.
 */
inline void destroy() {active=false;};
```
