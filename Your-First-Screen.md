**THIS PAGE IS WIP!**

This tutorial will walk you through making your first screen with Oak Tree.

# Creating Screens with `Control`s

Oak Tree guis are composed of trees of elements called `Control`s. On its own, `Control` has limited functionality but a variety of subclasses are available. `PanelControl`, for example, is a class that can have child `Control`s; it also has a few subclasses of its own, such as `RootPanelControl`, which forms the root (pun intended) of any `Control` tree.

## The Screen Class

To start, you will need to make a class extending `Screen` which initializes a `RootPanelControl`, calls `root.render()` to draw the root, and then calls `root.close()` so that the root and all its children will clean up when your screen closes.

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

If you were to open the screen right now, you would get an empty screen; the root is there, it just isn't visible at the moment. In the class constructor, you will need to add the following code so that the root actually renders.

```java
root.setAnchor(Anchor.CENTER);
root.setSize(100, 130);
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