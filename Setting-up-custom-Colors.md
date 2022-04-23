You need more colors? No problem, just define your own with the `Color` class:

```java
package dev.thatsnasu.ansi.examples;

import dev.thatsnasu.ansi.Color;
import dev.thatsnasu.ansi.Color3b;

public class AnsiExamples {
	
	
	public static void main(String[] args) {
		Color customHexColor = new Color("#8461ED");
		Color customRGBColor = new Color(255, 0, 68);
		System.out.println(customHexColor+"This text is in my custom hex color."+Color3b.RESET);
		System.out.println(customRGBColor+"This text is in my custom rgb color."+Color3b.RESET);
	}
}
```

This would result in:

![Setting-up-custom-Colors](https://user-images.githubusercontent.com/38265230/164910855-8b0a5f6b-adc1-4328-ab5f-a48fc575daee.png)

Pretty easy stuff right?

---

Next chapter will be about [setting up custom presets](https://github.com/thatsnasu/ansi/wiki/Setting-up-custom-Presets).