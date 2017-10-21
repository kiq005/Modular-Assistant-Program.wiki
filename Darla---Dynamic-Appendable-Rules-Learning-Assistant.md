# Darla - Dynamic Appendable Rules Learning Assistant
Darla is a assistant (now it is a module) that answer given inputs based on a database, that uses guided learning to output answers or do tasks. In general, Darla will receive a input, look for it in the procedure database, and if it is in there, Darla do the indicated procedure(like run a file, or display a output). 

The available commands to guide Darla's Learning are:

* `::exit` - Exit command
    * It is not working right now. Next Darla's update may fix it.
    * Set all the modules as inactive, and exit the MAP.
* `::log` - Display conversation log
* `::@xxx` - Indicate to append a xxx answer to the last input line.
* `::>xxx` - Indicate that the answer to the last line is the same as the xxx input.

## Creating Rules
The fastest way to learn how to create rules for Darla is by examples. Here we have a couple of them:

### Simple answers
Suppose that you want Darla to answer "Hi!" when you say "Hello". It's simple:
* First, you say `Hello`.
* Darla won't respond anything, because it doesn't know how to handle the input.
* Then, you append a rule to your last input `::@Hi!`, that means:
    * `::` is a command
    * `@` append
    * `Hi!` is the text
* Darla will confirm the new rule.

In this way, if you say "Hello" again, Darla answers you with "Hi!".

But whenever you say "Hello", Darla answers with "Hi!". Maybe you like it to answer differently each time you say "Hello". All you need to do is append another rule to the same input! Let's make Darla answer "Hello" with "Hello!" and "Hey!"
* Say `Hello`
* Darla will answer with `Hi!`
* Create a new rule with `::@Hello!`
* Darla will confirm the new rule.
* You say `Hello` again.
* Darla will answer with `Hi!` or `Hello!`
* Create a new rule with `::@Hey!`.
* Darla will confirm the new rule.

Now, if you say "Hello", Darla may answer with "Hi!", "Hello!" or "Hey!". Please, be aware that is not the intention of Darla to be a chatterbot, it can't handle the complex things that a chatterbox needs, if you want a chatterbot, you can use the [chatterbot] module!

### Point to
Suppose that you created the rules from the **Simple answers** example, so, you have Darla answering "Hello" with "Hi!", "Hello!" or "Hey!". But now you want it to answer "Hi" in the same way. You won't need to create all the same rules to "Hi", all you need to do is make "Hi" point to "Hello":
* Say `Hi`
* Darla won't respond anything, because it doesn't know how to handle the input.
* Create a pointer rule with `::>Hello`.
* Darla will confirm the new rule.
Now, when you say "Hi", Darla will answer with "Hi!", "Hello!" or "Hey!"