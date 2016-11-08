We are using a Component-Entity-System (CES) most similar to the one described on this page:
* http://www.gamedev.net/page/resources/_/technical/game-programming/implementing-component-entity-systems-r3382

Note that we may need to make exceptions to this system to facilitate communication between various systems.  For example, if the player presses the "Jump" button, the (theoretical) `InputRegistrationSystem` should change the `CreatureEventsComponent` to have a "Jump" event registered.

Other systems will naturally be interested to know if the player is jumping -- for example, a `PhysicsSystem` would affect the `VelocityComponent` of an object by applying gravity, and if a player had just began a jump, it should impart an upwards force by altering the `VelocityComponent` further.

Imagine also that several events may cause a player's state (RUNNING, JUMPING, etc.) to change, and we always want to run a section of code when the state changes.  If the `PhysicsSystem` determines that the player has hit the ground, the player's state should change to STANDING (from AIRBOURNE), but the `PhysicsSystem` should not be responsible for determining the side effects of that.  Instead, a "PlayerStateChanged" message should be sent to all Systems which should act upon that message as they see fit.

For example, see the following code when a player's state is set to DEAD:

	void changeState(PlayerState newState) {
		if (getState() != newState && getState() != PlayerState.DEAD) {
			setState(newState);
			
			switch(newState) {
				case RUNNING:
					runAnim.restart();
					break;
				case STANDING:
					idleAnim.restart();
					break;
				case DEAD:
					setHp(0);
					deathAnim.restart();
					break;
				case WALL_CLIMBING:
					wclimbAnim.restart();
					break;
			}
		}
	}

A message should be sent to all systems: "Component PlayerState has changed values from STANDING to DEAD".  The `LivingSystem` should respond by setting the `HealthComponent` to 0, and the `AnimationSystem` should respond by kicking off the death animation.

These are all examples and the precise names and interactions are subject to change.

### Further Reading
#### General CES Stuff
* http://gameprogrammingpatterns.com/component.html
* http://www.gamedev.net/page/resources/_/technical/game-programming/understanding-component-entity-systems-r3013 (See also part 2)
* https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system

#### Events
* http://gameprogrammingpatterns.com/component.html#how-do-components-communicate-with-each-other (See section **By sending messages**)
* http://gameprogrammingpatterns.com/event-queue.html
* https://www.gamedev.net/topic/643311-events-and-entity-component-systems/