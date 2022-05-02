In this chapter we will cover how to format text with predefined formats. Keep in mind, that this will only work in Environments (e.g. Consoles) that support ANSI Escape Sequences.

The most basic code would look something like this:
```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Format;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		System.out.println(Format.ITALIC+"Formatted Hello World!"+Format.RESET);
	}
}
```
and the output will look like this:

![Formatting-with-predefined-Formats](https://user-images.githubusercontent.com/38265230/164896981-582cb150-cd58-4806-9d1e-3e476874f98d.png)

Thats it. I call `Format.RESET` in this example - even though there is nothing more that gets printed - for good manner, since the ANSI Escape Sequences set Formatting and Coloring for everything that follows after. So if you find yourself wondering why some Formats or Colors get mixed up, take a second look, its probably a missing `Format.RESET`somewhere.

If you want to find out more about the predefined `Format`s, feel free to take a look at the documentation. All `Format`s are listet there, with a brief description which effect they will have.

---

In the next chapter we will cover [how to combine colors and formats](https://github.com/thatsnasu/ansi/wiki/Combining-Colors-and-Formats).