In this chapter we will cover how to color text with predefined colors. Keep in mind, that this will only work in Environments (e.g. Consoles) that support ANSI Escape Sequences.

The most basic code would look something like this:
```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Color3b;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		System.out.println(Color3b.CYAN+"Colored Hello World!"+Color3b.RESET);
	}
}
```
and will result in this:

![coloring-with-predefined-color3b](https://user-images.githubusercontent.com/38265230/164896790-8eb84c52-6868-4315-bee5-f194d614a3c7.png)

Thats it. Of course you can swap out the `Color3b` with `Color4b` or even `Color8b` which after all provide more predefined colors. But the overall process stays the same. I call `Color3b.RESET` in this example, even though there is nothing more that gets printed for good manner, since the ANSI Escape Sequences set Formatting and Coloring for everything that follows after. So if you find yourself wondering why some Formats or Colors get mixed up, take a second look, its probably a missing `Color3b.RESET`somewhere.

If you want to find out more about the predefined colors, feel free to take a look at the documentation. All predefined colors are listed with their name, rgb value and hexadecimal value.

---

In the next chapter we will cover [how to format with predefined formats](https://github.com/thatsnasu/ansi/wiki/Formatting-with-predefined-Formats).