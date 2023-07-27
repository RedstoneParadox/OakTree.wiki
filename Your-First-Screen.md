# **THIS PAGE IS WIP!**

# The Screen Class



```java
public class MyScreen extends Screen {
		private final RootPanelControl root = new RootPanelControl();

		protected TestScreen() {
			super(Text.empty());
		}

		@Override
		public void render(GuiGraphics graphics, int mouseX, int mouseY, float delta) {
			root.render(graphics, mouseX, mouseY, delta);
		}

		@Override
		public boolean isPauseScreen() {
			return false;
		}

		@Override
		public void closeScreen() {
			root.close();
			super.closeScreen();
		}
	}
```

## Setting up the `RootPanelControl`

If you were to open the screen right now, you would see a tiny pixel in the top left, which is the `RootPanelControl`. In the class constructor, add the following code.

```java
root.setAnchor(Anchor.CENTER);
root.setSize(160, 160);
root.setName("base");
```

`setAnchor(Anchor.CENTER)` will align the root over the center of the screen, `setSize(100, 30)` will set the size of the panel to 160x160 pixels, and `setName("base")` will set the name of the panel to `base`. A `Control`'s name is used by `Theme`s to apply a `Painter`; more on that in a later tutorial.

# Adding Some Text

Rendering a background is nice and all, but only having a background is a bit boring, so let's use a `LabelControl` to add some text. To do this, you can add the following code to your screen's constructor:

```java
LabelControl label = new LabelControl();

label.setText("Hello, world!");
label.setAnchor(Anchor.CENTER);
label.setFontColor(Color.DARK_GREY);
label.setSize(62, 9);
root.addChild(label);
```