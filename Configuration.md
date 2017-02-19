There are several variables available to configure subterrain found in control.lua.


* BELT_COST_MULTIPLIER - DEFAULT (integer, cannot be floating point): 1

Change this if you want the mod to take more belts for the same distance, for balancing.

* PIPE_COST_MULTIPLIER - DEFAULT (integer, cannot be floating point): 1

Change this if you want the mod to take more pipe for the same distance, for balancing

* SHOULD_REFUND_BELTS - DEFAULT (boolean): true

Change this to false if you'd like to not get the belts back when you break the pair of belts.

* SHOULD_REFUND_PIPES - DEFAULT (boolean): true

Change this to false if pipes should not be refunded.

* SHOULD_REFUND_IF_DESTROYED - DEFAULT (boolean): true

Change this to false if belts and pipes should not be refunded when the pair is broken by damage.

* BELT_REFUND_MULTIPLIER - DEFAULT (floating point): 1.0

Change this if you'd like to change what percentage of belts get returned when breaking the pair of belts. 0 means no belts, 0.5 means 50% of belts used, 2 for twice the amount used, etc. Overridden if SHOULD_REFUND_BELTS is false.

* PIPE_REFUND_MULTIPLIER - DEFAULT (floating point): 1.0

Change this if you'd like to change what percentage of pipes get returned when breaking the pair of pipe to grounds. For valid numbers, see field above.
