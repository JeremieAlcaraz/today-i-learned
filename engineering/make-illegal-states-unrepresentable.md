# Make Illegal States Unrepresentable

I came across an elegant design principle: make invalid states impossible to represent.

Imagine a task with two independent checkboxes:

- In progress: checked
- Done: checked

Both can be selected at once, even though the states contradict each other.

With one required status property instead, I can choose exactly one: To do, In progress, or Done.

Rather than detecting and correcting certain mistakes, I can design a system that prevents them from happening in the first place.

And this idea goes well beyond code!

[Further reading: Bryan O'Sullivan — On the Value of Strong Static Typing (quoting Yaron Minsky)](https://www.serpentine.com/2007/07/29/on-the-value-of-strong-static-typing/)
