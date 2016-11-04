This page describes the high-level concept of how the current GUIComponents work.  **This may change to be more like a [ECS](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system) as that system takes off for the in-world game objects.**

At a high level, GUI Components represent parts of a GUI.  They include windows, checkboxes, images, buttons, sliders, etc.  They can be broadly separated into decorative/visual components ([IGUIComponent](https://github.com/DiputsMonro/CastleFight/blob/master/CastleFight/src/gui/IGUIComponent.java)) and interactive components ([IGUIDataComponent](https://github.com/DiputsMonro/CastleFight/blob/master/CastleFight/src/gui/IGUIDataComponent.java)).  While both components have some visual representation, interactive components can be interacted with by the user.  When an interactive component is manipulated by the user (or otherwise feels that it should), it can send a message to listener objects ([IGUIDataReceiver](https://github.com/DiputsMonro/CastleFight/blob/master/CastleFight/src/gui/IGUIDataReceiver.java)) that will act upon that message (for example, by printing a message to the screen).  In this way, the user can affect the program through the GUI.

All GUIComponents have an `update()` function that it called every frame to allow them to update their internal state (such as for animations, or to see if the mouse is hovering over them).  It is the responsibility of parent GUIComponents (such as GUIWindows) to call the `update()` function of their children.  During their `update()` logic, an interactive component may decide to send a message to it's listeners.  For example, here is the `update()` function for [GUICheckbox](https://github.com/DiputsMonro/CastleFight/blob/master/CastleFight/src/gui/GUICheckbox.java):

	public void update(Vector2D mpos) {
		if (inBounds(mpos.sub(pos))) {
			drawCol = Color.yellow;
			if (MouseHelper.click(0)) {
				checked = !checked;
				notifyReceivers(checked);
			}
		}
		else
			drawCol = col;
	}

If the mouse is within the checkbox, it's color will change to yellow.  If the mouse is clicked while within the checkbox, the checkbox will toggle its state and notify it's listeners (receivers).

Before a receiver can do anything with the message it's sent, the senders (data components) must be registered with it.  When a data component is registered with a receiver, a unique ID is chosen to represent that data component to that receiver, so that the receiver knows who the message is coming from.  Then, the receiver can choose how to react to that message in it's `update()` function.  (This function name should probably be changed...)

Here's an example of a checkbox and receiver in action.  From the [game.Game](https://github.com/DiputsMonro/CastleFight/blob/master/CastleFight/src/game/Game.java) class (this will probably be refactored out later):

	AGUIDataReceiver<String> torchlightRcvr = new AGUIDataReceiver<String>() {

		@Override
		public void update(String id, Object arg) {
			Color col = TileObjectTorch.lightColor;
			
			if (id.equals("Draw"))
				Camera.setLighting((boolean) arg);
			/* ... Some code removed ... */
			else
				System.err.format("torchlightRcvr received unrecognized update ID: \"%s\"\n", id);
		}
		
	};
	
	GUICheckbox pauseCB = new GUICheckbox("Draw lighting", false);
	torchlightRcvr.registerDataInput("Draw", pauseCB);
	pauseWin.addComponent(pauseCB, new Vector2D(10, 50));

We create an anonymous AGUIDataReceiver to handle messages from the pause window GUI and call it `torchlightRcvr`.  We define in it's `update()` method a handler for messages from a component called "Draw".  If the message can be cast as a `boolean`, we change the lighting attribute of the `Camera` to that value.

Then, we create `pauseCB`, a GUICheckbox (a data component) with the display name "Draw lighting" that is set to `false` by default.  We register this checkbox with `torchlightRcvr` under the name "Draw", and add it to the window.

Therefore, when the user clicks the checkbox in the pause window, a message will be sent to `torchlightRcvr` with the id "Draw" and a boolean value, and it will modify the lighting state of the `Camera` accordingly.