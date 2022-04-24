If you do not want to set colors and formatting options every time you print something, then its time to create custom presets, like so:

```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Ansi;
import dev.thatsnasu.ansi.Color3b;
import dev.thatsnasu.ansi.Color8b;
import dev.thatsnasu.ansi.Format;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		Ansi defaultMessage = new Ansi(Color8b.GALLERY);
		Ansi information = new Ansi(Color3b.CYAN);
		Ansi warning = new Ansi(Color3b.YELLOW, Format.ITALIC);
		Ansi error = new Ansi(Color8b.GUARDSMAN_RED, new Format[] {
				Format.UNDERLINE,
				Format.BOLD,
				Format.ITALIC
		});

		System.out.println(information.getAnsiEscape()+"This is definitly an information."+Color3b.RESET);
		System.out.println(defaultMessage.getAnsiEscape()+"This is some default message."+Color3b.RESET);
		System.out.println(warning.getAnsiEscape()+"This is a non-critical warning."+Color3b.RESET);
		System.out.println(defaultMessage.getAnsiEscape()+"This is some default message."+Color3b.RESET);
		System.out.println(error.getAnsiEscape()+"This is an error, you should fix that ASAP."+Color3b.RESET);
	}
}
```

I know, thats a whole bunch of `System.out.println()`'s there, but do not forget that this is just an example which would result in:

![Setting-up-custom-Presets](https://user-images.githubusercontent.com/38265230/164911347-e7595d5b-90a1-4446-90f1-b9a1832ff05d.png)

Keep in mind that you can always add, remove and overwrite colors and formatting options after instantiating the `Ansi` class with the methods provided.

You made it! Thats all you need to know to use Ansi in your projects. If you want to dive in deeper, feel free to have a look at the documentation, or open an [issue](https://github.com/thatsnasu/ansi/issues). Have fun coding and using this library.