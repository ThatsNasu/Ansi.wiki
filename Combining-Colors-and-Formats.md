Like already stated in the coloring and formatting chapters, forgetting to `Color3b.RESET` / `Format.RESET` (both do the same), can relate in mixing up formats and colorings. But we can use this to our advantage too! For example lets print some log messages with different formatting and coloring options:

```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Color3b;
import dev.thatsnasu.ansi.Format;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		System.out.println(Color3b.CYAN+"[Information] This could be an informational message."+Color3b.RESET);
		System.out.println(Color3b.YELLOW+""+Format.ITALIC+"[Warning] This could be a warning about something thats not critical, but should be investigated."+Color3b.RESET);
		System.out.println(Color3b.RED+""+Format.BOLD+""+Format.UNDERLINE+"[Error] This could be an error, that leads to a programm crash."+Color3b.RESET);
	}
}
```

The above code would result in something like this:

![Combining-Colors-and-Formats-basic](https://user-images.githubusercontent.com/38265230/164908928-9422d7be-91e0-4932-b4a6-3b71da57a919.png)

That would do for smaller projects, but i would recommend start using the `Ansi` class from this point on. The code will get a bit beefier, but its way more readable on the long run. Lets try this with a litte example:

```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Ansi;
import dev.thatsnasu.ansi.Color3b;
import dev.thatsnasu.ansi.Format;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		Format[] errorFormats = new Format[] {
				Format.BOLD,
				Format.UNDERLINE
		};
		System.out.println(Ansi.getAnsiEscape(Color3b.CYAN)+"[Information] This could be an informational message."+Color3b.RESET);
		System.out.println(Ansi.getAnsiEscape(Color3b.YELLOW, Format.ITALIC)+"[Warning] This could be a warning about something thats not critical, but should be investigated."+Color3b.RESET);
		System.out.println(Ansi.getAnsiEscape(Color3b.RED, errorFormats)+"[Error] This could be an error, that leads to a programm crash."+Color3b.RESET);
	}
}
```

This code gives us the exact same output, but the more format options you use, the easier it is to read. Like always you can combine and swap out `Color3b`, `Color4b` and `Color8b`.

---

Next chapter is about [setting up custom colors](https://github.com/thatsnasu/ansi/wiki/Setting-up-custom-Colors).