# Mechanic File Command Reference
A complete, though not fully comprehensive, list of all commands usable in creating your own XivMechanicSim mechanics files. Please let me know if anything here seems incorrect!

## CollisionArea
Defines the visual area and hitbox of mechanics.

### RoundCollisionArea
A collision area whose outer border is round. Adjusting the angle can create anything from small cones to full circles.

- float radius;
  - First variable of `collisionShapeParams`.
- float angle;
  - Second variable of `collisionShapeParams`.
- float innerRadius;
  - Third variable of `collisionShapeParams`. If defined, the area from the collision area's center to this value will be excluded from collision, creating a donut effect.

### RectangleCollisionArea
A simple collision area that only has two dimensions.

- float width;
  - First variable of `collisionShapeParams`.
- float length;
  - Second variable of `collisionShapeParams`.

## Condition
Defines an if statement that changes which mechanic events to execute based on player attributes.

- bool invertStatus;
  - Returns !condition.

### CheckPlayerStatus
True if player has the defined status effect(s).

- string statusName;
- List\<string\> statusNames;
- bool checkAnyStatusInList;
  - If a List is defined, defaults to requiring all listed statuses unless this is true.

### CheckPlayerFacingAway
True if the player is looking at least 45 degrees away from the parent mechanic's center.

### CheckPlayerIsMechanicTarget
True if the player is defined as a target of the parent mechanic.

### CheckMultipleConditions
True if any child conditions are met, or all conditions with the appropriate bool.

- List\<Condition\> conditions;
- bool requireAll;

## MechanicEffect
Effects to apply to players on mechanic execution.

### DamageEffect
- string name;
- string damageType;
- float damageAmount;
- int maxStackAmount;
  - Defining this causes damage to be equally divided among players hit, up to the provided amount.

### ProximityDamageEffect
Deals less damage the further away a player is from the parent mechanic's center. Doesn't appear to be fully functional.

- string name;
- string damageType;
- float maxDistance; 
  - At this distance or further, minimum damage is taken.
- float maxDamageAmount; 
  - Damage dealt at the mechanic's center.
- float minDamageAmount;
  - Damage dealt at max distance or further.


### WildChargeDamageEffect
An attack where the closest players take extra damage. Doesn't appear to be fully functional.

- string name;
- string damageType;
- int numFrontPlayers;
  - How many players take damage based on the `damageAmountFront` value. Defaults to 1 if undefined.
- float damageAmountFront;
  - Damage dealt to the front players.
- float damageAmountBack;
  - Damage dealt to everyone else.
- int maxStackAmount;
  - Defining this causes damage to be equally divided among players hit, up to the provided amount.

### ApplyStatusEffect
Applies a status effect to all affected players. 

- string referenceStatusName;
- float overrideDuration;
  - If defined, forces an existing status duration to this value when reapplying.

### RemoveStatusEffect
Removes a status effect from all affected players.

- string referenceStatusName;
- bool doExpireEvent;
  - If a mechanic is defined to happen upon the natural expiration of a status, this triggers it regardless when set to true.

### RemoveStatusStackEffect
Removes a single stack of a stackable status from all affected players.

- string referenceStatusName;

### KnockbackEffect
Knocks players back or draws them in.

- bool canArmsLength;
  - If true, the mechanic can be nullified when knockback resist is active.
- bool isDrawIn;
  - If true, reverses knockback direction to draw the target towards the parent mechanic's center.
- bool ignoreTerrain;
  - If true, the target is intangible to terrain until the knockback resolves.
- float knockbackDistance;
- float additionalKnockbackSpeed; 
  - How much faster the knockback should finsh resolving than the default speed of 3. Due to a bug, this only applies to drawin effects and knockbacks whose parent mechanic is a tether.

## MechanicProperties
Defines a mechanic in its entirety, containing both basic properties as well as `MechanicEvent`s.

- bool isTerrain;
  - If true, the mechanic's hitbox is impassable by players.
- bool isTargeted;
  - If true, the mechanic accepts a `TargetingScheme` when being called and will be able to execute events based on the targets given.
- float followSpeed;
  - If defined, and a target is provided, the mechanic will follow the target at the defined speed.
- CollisionShape collisionShape;
- Vector4 collisionShapeParams;
  - Defines the properties of the `CollisionShape`. Each shape uses these differently; see the `CollisionShape` section for more information. The fourth value is reserved for future expansion and is currently unused.
- string colorHtml;
- bool visible;
  - If true, the mechanic will display an area of effect indicator on the field matching its `CollisionShape`.
- float persistentTickInterval;
  - If the mechanic is persistent, defines how often its event will trigger.
- float persistentActivationDelay;
  - If the mechanic is persistent, defines how long it will remain dormant before beginning to trigger its event.
- MechanicEvent mechanic;
- MechanicEvent persistentMechanic;
- string mechanicTag;
  - This is a free use string field, primarily intended to mark specific mechanics for the `ClearMechanicsWithTag` event.
- List\<int\> staticTargetIds;
  - Defines a list of target IDs that will persist through RNG events and reshuffling. Largely redundant due to the ability of mechanics to remember the `TargetingScheme` they were called with as well as create new ones on the fly.

## MechanicEvent
Defines events that allow mechanics to interact with the game world.

### ApplyEffectToPlayers
Applies an effect to all players inside the mechanic hitbox.

- bool affectLivingOnly;
  - If false, effects will still apply to KO'd players. Defaults to true.
- Condition condition;
  - If the condition is undefined or satisfied, `effect` or `effects` will be executed. If it is defined and unsatisfied, `failedConditionEffect` or `failedConditionEffects` will be executed instead.
- MechanicEffect effect;
- List\<MechanicEffect\> effects;
- MechanicEffect failedConditionEffect;
- List\<MechanicEffect\> failedConditionEffects;
  - None of the above four fields are mandatory; any not defined will be safely passed over.

### ApplyEffectToTargetOnly
Applies an effect to the target only, ignoring the mechanic's hitbox entirely.

- Condition condition;
  - If the condition is undefined or satisfied, `effect` or `effects` will be executed. If it is defined and unsatisfied, `failedConditionEffect` or `failedConditionEffects` will be executed instead, if defined.
- MechanicEffect effect;
- List\<MechanicEffect\> effects;
- MechanicEffect failedConditionEffect;
- List\<MechanicEffect\> failedConditionEffects;
  - None of the above four fields are mandatory; any not defined will be safely passed over.

### CheckNumberOfPlayers
Executes another event based on the number of players in the mechanic's hitbox.

- string expressionFormat;
  - Accepts the token `{0}` to stand in for the total number of players, as well as simple arithmetic and comparative operators, e.g. `"{0} \> 4"`, `"{0} / 2 \>= 3"`, `"{0} % 2 = 0"`.
- bool ignoreInvincible;
  - If true, players with raise immunity will not count towards the total.
- Condition condition;
  - If defined, only players meeting the condition will count towards the total.
- MechanicEvent successEvent;
- MechanicEvent failEvent;
  - Neither of the above two fields are mandatory; any not defined will be safely passed over.

### CheckMechanicDepth
`MechanicEvent`s can trigger other `MechanicEvent`s; this executes another event based on how many layers of recursion deep the parent mechanic is.

- string expressionFormat;
  - Accepts the token `{0}` to stand in for the mechanic depth, as well as simple arithmetic and comparative operators, e.g. `"{0} \> 4"`, `"{0} / 2 \>= 3"`, `"{0} % 2 = 0"`.
- MechanicEvent successEvent;
- MechanicEvent failEvent;
  - Neither of the above two fields are mandatory; any not defined will be safely passed over.

### CheckMechanicTimer
Executes another event based on how long the parent mechanic has been executing, in seconds.

- string expressionFormat;
  - Accepts the token `{0}` to stand in for the number of seconds since the parent mechanic began, as well as simple arithmetic and comparative operators, e.g. `"{0} \> 4"`, `"{0} / 2 \>= 3"`, `"{0} % 2 = 0"`.
- MechanicEvent successEvent;
- MechanicEvent failEvent;
  - Neither of the above two fields are mandatory; any not defined will be safely passed over.

### ResetMechanicTimer
Initializes the parent mechanic's execution timer to 0.

### PausePersistentEvent
If the parent mechanic is persistent, disables its execution for the amount of seconds defined.

- float duration;

### ModifyMechanicEvent
Modifies the properties of the parent mechanic to match those defined in the reference mechanic. Cannot be used to alter collision shape, child mechanic lists, or target IDs.

- string referenceMechanicName;

### EndMechanic
If the parent mechanic is persistent, forcibly ends it early.

### SpawnMechanicEvent
Executes a new `MechanicEvent` with the defined properties.

- string referenceMechanicName;
- Vector2 position;
  - If not defined, defaults to `(0, 0)`.
- float rotation;
- bool isPositionRelative;
  - If true, the new mechanic will inherit the position of its parent before adding its own.
- bool isRotationRelative;
  - If true, the new mechanic will inherit the rotation of its parent before adding its own.
- bool resetMechanicDepth;
  - If true, the defined recursive depth of the new mechanic will be forced to 0.

### SpawnTargetedEvents
Spawns a copy of a mechanic for each defined target.

- TargetingScheme targetingScheme;
- string referenceMechanicName;
- Vector2 position;
 - If not defined, defaults to `(0, 0)`.
- float rotation;
- bool isPositionRelative;
  - If true, the new mechanic will inherit the position of its parent before adding its own.
- bool isRotationRelative;
  - If true, the new mechanic will inherit the rotation of its parent before adding its own.
- bool resetMechanicDepth;
  - If true, the defined recursive depth of the new mechanic will be forced to 0.
- bool spawnOnTarget;
  - If true, the new mechanic's position will be set to the target's position.
- bool resetMechanicDepth;
  - If true, the defined recursive depth of the new mechanic will be forced to 0.

### SpawnTethersBetweenPlayers
Spawns one or multiple sets of tethers between specific player pairs.

- string referenceTetherName;
- List\<int\> tetherIndices;
  - An even amount of integers must be defined. Each set of two integers forms a tether pair; e.g. the list `{0, 1, 2, 3}` would tether index 0 and 1 of the `TargetingScheme` together, as well as tethering index 2 and 3 together. If the number of indices exceeds the length of the `TargetingScheme`, it will loop back around to the beginning.
- TargetingScheme targetingScheme;
- TargetingScheme targetingScheme2;
  - Not mandatory. If defined, odd tether indices will pick from `targetingScheme` and even tether indices will pick from `targetingScheme2`; otherwise all indices will pick only from `targetingScheme`.

### SpawnTethersToPlayers
Spawns tethers between the parent mechanic's center and each targeted player.

- TargetingScheme targetingScheme;
- string referenceTetherName;
- Vector3 tetherOffset;
  - Defines a visual offset for how far the end of the tether should appear from the parent mechanic's center.

### SpawnVisualObject
Defines a graphic not directly attached to any spawned entity.

- Vector3 relativePosition;
  - Defines how far offset the graphic should be from the parent mechanic's center.
- Vector3 eulerAngles;
  - Defines the rotation of the visual object.
- bool isRotationRelative;
  - If true, the visual object will inherit the rotation of its parent before adding its own.
- bool isBillboard;
  - If true, the visual object will always face the camera.
- string colorHtml;
  - If undefined, defaults to #000000.
- bool spawnOnPlayer;
  - If true, the visual object's position will be set to the position of the parent mechanic's target.
- string textureFilePath;
- Vector3 scale;
- float visualDuration;

### SpawnEnemy
Creates a hostile entity, which will appear on the enmity list, follow whoever has the highest enmity on it, and perform a defined mechanic event.

- string enemyName;
- string textureFilePath;
- string colorHtml;
- int maxHp;
- float baseMoveSpeed;
- float hitboxSize;
- float rotation;
- bool isPositionRelative;
  - If true, the enemy will inherit the position of the mechanic which spawned it before adding its own.
- bool isRotationRelative;
  - If true, the enemy will inherit the rotation of the mechanic which spawned it before adding its own.
- bool isTargetable;
- bool showInEnemyList;
- bool isVisible;
  - If not defined, the above three bools default to true.
- Vector3 visualPosition;
  - Defines how far offset the enemy's graphic should be from the center of its hitbox.
- Vector3 visualScale;
  - Defines how large the enemy's graphic should appear without affecting its hitbox size.
- string referenceMechanicName;
  - This mechanic will be executed as soon as the enemy spawns.
- string deathMechanicName;
  - This mechanic will be executed when the enemy's HP reaches zero.
- Vector2 position;
  - If not defined, defaults to `(0, 0)`.

### SetEnemyTargetability
Toggles whether or not the enemy executing this event can be targeted.

- bool isTargetable;

### SetEnemyShowInEnemyList
Toggles whether or not the enemy executing this event will appear in the enmity list.

- bool showInEnemyList;

### SetEnemyMovement
Moves the enemy executing this event to a specified position.

- Vector2 position;
- TargetingScheme moveToTarget;
  - If defined, overrides `isPositionRelative; `position` will always be relative to the target's location.
- bool isPositionRelative;
- float movementTime;
  - Defines how long it takes to complete the movement. If set to a negative value, the enemy will turn towards the defined position, but won't move; this can be used to change the enemy's facing. If set to `float.NegativeInfinity`, the enemy will be immobilized, and won't follow the highest player in the enmity list nor turn to face them until another `SetEnemyMovement` event is triggered.

### SetEnemyMovementPath
Defines a list of waypoints for the enemy executing this event to move between.

- MovementPath path;
- float interpolationTime;
  - Defines how long to interpolate between the current position and the starting position of the `MovementPath`.

### SetEnemyBaseSpeed
Modifies how fast the enemy executing this event can move while following the player with the highest enmity.

- float baseMoveSpeed;

### SetEnemyVisible
Modifies whether or not the enemy executing this event is being rendered.

- bool visible;

### SetEnemyTexture
Modifies the graphic used for the enemy executing this event. Untested at high ping.

- string filePath;

### StartCastBar
Begins a castbar from the enemy executing this event. The enemy will not move nor turn until the castbar concludes; beyond that, this event is purely graphical and does not trigger any further events on its own.

- string castName;
- float duration;

### SetEnemyAggro
Adds enmity from the enemy executing this event to each targeted player, adding them to the targeted players' enemy lists as well. Useful for aligning enemy timelines to ensure they synchronize with each other.

- TargetingScheme targetingScheme;
- int aggroAmount;
  - Defaults to 1 if not defined.

### ClearMechanicsWithTag
Destroys currently executing mechanics with the defined `mechanicTag` value. Be careful how you use this, as the destruction is quite forceful and leaves destroyed mechanics prone to lingering events and race conditions.

- string mechanicTag;

### WaitEvent
Does nothing for the specified amount of time. Used with `ExecuteMultipleEvents` to synchronize events to a desired timeline.

- float timeToWait;
- string expressionFormat;
  - If defined, accepts the token `{0}` to stand in for the mechanic depth of the executing mechanic, as well as simple arithmetic, e.g. `"{0} + 4"`. The resulting value will be used as the number of seconds to wait, overriding `timeToWait` entirely.

### WaitForAggro
Halts further event execution in an `ExecuteMultipleEvents` list until a player gains aggro on the parent enemy of the list.

### ReshufflePlayerIds
Randomizes player IDs, meaning that any `TargetingScheme`s with multiple players to randomly choose from may choose new targets. Does not affect mechanics that have already obtained a `TargetingScheme`.

### ReshuffleMechanicRng
Randomizes mechanic targets in an existing mechanic without reshuffling player IDs globally. Only usable for specific `TargetingScheme`s with `permuteUsingMechanic` set to true.

### SetGlobalInt
Defines a global integer that other mechanics can use.

- string variableName;
- int value;

### UpdateGlobalInt
Performs math on two global integers and stores the result.

- string variableNameA;
- string variableNameB;
- string expressionFormat;
  - Accepts the tokens `{0}` and `{1} to stand in for `variableNameA` and `variableNameB` respectively, as well as simple arithmetic operators, e.g. `"{0} + {1} * 3"`. The result is converted to an integer and stored in `variableNameA`.

### SetGlobalIntFromCurrentHp
Saves the parent enemy's health to a global integer. If the mechanic has no parent enemy, saves 0 to the global integer.

- string variableName;

### SetCurrentHpFromGlobalInt
Sets the parent enemy's health to a value saved in a global integer.

- string variableName;

### WaitForGlobalInt
Halts further event execution in an `ExecuteMultipleEvents` list until the defined global integer exists and matches the defined value.

- string variableName;
- int value;

### ExecuteMultipleEvents
Executes a list of events in sequence.

- List\<MechanicEvent\> events;

### ExecuteMultipleEventsParallel
Executes a list of events in parallel, bypassing any waits or delays.

- List\<MechanicEvent\> events;

### ExecuteRandomEvents
Executes a number of events in parallel, selected randomly from the defined mechanic pool.

- string mechanicPoolName;
- int numberToSpawn;
  - Defaults to 1 if not defined.

### ExecuteRandomEventSequence
Executes a specific index from a mechanic pool. The pool's indices are randomized each time the simulator is started, but remain consistent until it is reset or randomized.

- string mechanicPoolName;
- int mechanicIndex;

### ReshuffleMechanicPoolIds
Re-randomizes the indices of a mechanic pool.
 
- string mechanicPoolName;

## MovementPath
Defines a set path for enemies to follow automatically. Currently, only one path type exists.

### CircleMovementPath
Defines a path where the enemy will continuously move along the edge of a defined circle.

- Vector2 center;
  - Defaults to `(0, 0)` if not defined.
- float degreesPerSecond;
- float radius;
- float startAngle;

## StatusEffectData
Defines a status effect attached to a player, indicating additional conditions they are afflicted with or pending events when they expire.

- bool beneficial;
  - Defines whether the status is considered beneficial (buff) or detrimental (debuff).
- string statusIconPath;
  - Defining a status icon is not mandatory; if undefined, the status will apply but be invisible to the player ingame. Useful for creating complex conditional effects.
- string statusName;
- string statusDescription;
  - Status effect descriptions are not currently visible in the simulator, but it's good practice to fill this in for future expansion.
- DisableType disableType;
  - Disables certain interactions based on the enum bitmask provided. Possible values in ascending order are `DisableType.None`, `DisableType.Movement`, `DisableType.Actions`, `DisableType.Knockback`, `DisableType.Damage`, and `DisableType.Statuses`.
- float duration;
- float tickInterval;
  - Defines how often damage over time and healing over time effects granted by a status should be processed.
- bool shouldKeepOnDeath;
  - If true, the status will not be removed from a player when they are KO'd.
- bool trueStatus;
  - If true, the status will apply even when a player already has another status granting them the effect of `DisableType.Statuses`.
- float spreadDistance;
  - If defined, the status will replicate to any player getting within the defined distance of a player already under its effect.
- bool forceExpireOnPlayerDeath;
  - True by default. If set to false, any `MechanicEvent` defined to occur when a status expires will not occur if the player is KO'd before it can do so.
- int maxStacks;
  - If defined, the status is able to stack multiple timesup to the defined amount
- bool canOverwriteStatus;
  - True by default. If set to false, the status cannot be reapplied until it expires.
- float speedModifier;
  - If defined, multiplies the player's speed by the defined amount for the duration of the status.
- bool allowDuplicates;
  - If true, players will be able to receive multiple instances of the status instead of subsequent applications refreshing its timer.

### DamageModifier
Multiplies all damage from `DamageEffects` of a matching damage type by the defined multiplier.

- float damageMultiplier;
- string damageType;

### DamageOverTime
Deals damage to the affected player once every `tickInterval` seconds. If multiple stacks are applied, damage will be multiplied by the number of stacks.

- float damageAmount;
- string damageType;

### HealOverTime
Heals the affected player once every `tickInterval` seconds. If multiple stacks are applied, healing will be multiplied by the number of stacks.

- float healAmount;

### DamageShield
Nullifies the next damage received up to the defined amount.

- float shieldAmount;

### SpawnMechanicOnExpire
Spawns a new mechanic on the player once the status timer reaches zero. Depending on the provided variables, the mechanic can also be triggered if the status is forced to expire through death or other mechanic events.

- string referenceMechanicName;
- float rotation;
- bool isRotationRelative;
  - If true, the mechanic's rotation will begin relative to the player's facing before adding its own rotation.

### SpawnMechanicOnReachStacks
Spawns a new mechanic on the player once they acquire the specified number of stacks.

- string referenceMechanicName;
- float rotation;
- bool isRotationRelative;
  - If true, the mechanic's rotation will begin relative to the player's facing before adding its own rotation.
- int requiredStacks;
- bool forceExpireOnReachStacks;
  - If true, the status will immediately expire once triggering the defined mechanic.

### CheckConditionOnApply
Spawns one of two new mechanics on the player as it is applied to them, depending whether or not they satisfy the defined condition.

- Condition condition;
- string successMechanicName;
- string failedMechanicName;
- float rotation;
- bool isRotationRelative;
  - If true, the mechanic's rotation will begin relative to the player's facing before adding its own rotation.
- bool forceExpireOnConditionMatch;
  - If true, the status will immediately expire once triggering either defined mechanic.

### CompoundStatusEffect
Combines the effect of multiple status effect types, allowing such combinations as a status that deals damage over time while spawning a mechanic when it expires. Note that the compounding only affects application effects, tick effects, and status expiration mechanics; variables global to all statuses, such as `statusName`, `duration` and `maxStacks`, are only read from the `CompoundStatusEffect` itself rather than its children.

- List\<StatusEffectData\> statusEffectComponents;

## TargetingScheme
Defines how a targeted mechanic picks its targets from among the players present.

- Condition targetCondition;
  - If defined, players must additionally pass this condition to be targeted by the scheme.
- int totalTargetsNeeded;
  - If defined, the scheme will attempt to acquire exactly this many targets, dropping additional targets if too many are provided and targeting random players (potentially retargeting existing targets) if too few are provided.
- bool manuallySetTargetsNeeded;
  - True by default, causing scheme types that require a list of `targetIds` to overwrite `totalTargetsNeeded` with the length of the provided ID list unless this is set to false.
- bool dropExtraEvents;
  - If true, and `totalTargetsNeeded` is defined but fails to reach its threshold, additional targets will not be picked to reach the threshold.
- bool targetLivingOnly;
  - True by default. If set to false, KO'd players can still be targeted by the scheme.
- TargetingScheme fallbackTargetingScheme;
  - If defined, `dropExtraEvents` is not set to true, and `totalTargetsNeeded` is also defined but fails to reach its threshold, this `TargetingScheme` will attempt to target additional players up to the remaining threshold requirement. If sufficient targets are still not acquired, random players will once again be targeted until the threshold is met.

### TargetExistingTarget
Inherits the `TargetingScheme` from the `MechanicEvent` creating this scheme.

### TargetAllPlayers
What it says on the tin.

### TargetRandomPlayers
Selects targets at random out of all eligible players.

- int numTargets;
  - If not defined, only one random player will be targeted.

### TargetSpecificPlayerIds
Selects targets based on a defined list of IDs, with each player receiving their own integer ID starting from 0 and ascending. These IDs are randomized every time the simulator is started, but remain consistent throughout runtime unless a `ReshufflePlayerIds` event is run.

- List\<int\> targetIds;
- bool permuteUsingMechanic;
  - If true, the targets are shuffled based on mechanic RNG, allowing them to be reshuffled through a `ReshuffleMechanicRng` event without affecting player IDs.

### TargetSpecificPlayerIdsByClass
Selects targets based on a defined list of IDs, further discriminating based on the role they selected when entering the simulator. 

- List\<int\> targetIds;
- PlayerClassType classType;
  - Valid options are currently `PlayerClassType.Tank`, `PlayerClassType.Healer`, and `PlayerClassType.Dps`.
- bool invertCheck;
  - If true, all players except those of the selected `classType` are eligible for targeting.
- bool permuteUsingMechanic;
  - If true, the targets are shuffled based on mechanic RNG, allowing them to be reshuffled through a `ReshuffleMechanicRng` event without affecting player IDs.

### TargetSpecificProximityPlayers
Selects targets based on their distance from the parent mechanic's center.

- List\<int\> targetIds;
- bool targetNthFurthest;
  - If true, the furthest players from the mechanic will be prioritized for targeting, rather than the closest players.
- bool useWildChargeDistanceFormula;
  - If true, proximity will be calculated using a straight line vector from the mechanic's rotation angle, rather than absolute distance. Imagine the shore of a beach; someone far from the center of the beach but near the water line would be closer in proximity than someone right at the center but further back from the water.
- bool onlyIncludeTargetsInAoeHitbox;
  - If true, only players inside the parent mechanic's `CollisionArea` will be eligible for targeting.

### TargetNthHighestAggro
Targets the player who is the defined number of spots away from the top of the enmity list.

- int targetId;

### TargetTetheredPlayers
Selects all players currently attached to a tether owned by the parent mechanic.

### TargetPlayersInsideAoe
Selects all players inside the parent mechanic's `CollisionArea`.

### UnionTargetingSchemes
Combines the results of multiple `TargetingScheme`s into one, targeting all players from each.

- List\<TargetingScheme\> targetingSchemes;

### IntersectTargetingSchemes
Selects targets that appear in both of two different `TargetingScheme`s.

- TargetingScheme targetingSchemeA;
- TargetingScheme targetingSchemeB;

## TetherProperties
Defines a tether in its entirety, containing both basic properties as well as `TetherEvent`s.

- string colorHtml;
  - The default color of the tether.
- string colorHtml2;
  - The potential color of the tether as a result of `colorDistanceFunction`.
- string colorDistanceFunction;
  - If defined, accepts the token `{0}` to stand in for the length of the tether, as well as simple arithmetic operators, e.g. `"{0} / 10"`. If the function's result is 0 or less, the tether's color will be `colorHtml`; if the function's result is 1 or more, the tether's color will be `colorHtml2`; and if the function's result is in between, the tether's color will linearly interpolate between the two defined colors.
- float tetherDuration;
- bool visible;
- TetherEvent breakMechanic;
  - Defines an event to execute when the tether is broken.
- TetherEvent persistentMechanic;
  - Defines an event to execute every tick that the tether is active.
- TetherEvent interceptMechanic;
  - Defines an event to execute when another player touches the middle of the tether.
- float persistentTickInterval;
  - If the tether has a persistent mechanic, defines how often it will repeat.
- float persistentActivationDelay;
  - If the tether has a persistent mechanic, defines how long it will remain dormant before beginning to trigger its event.
- float interceptTickInterval;
  - If the tether is interceptable, determines how often it will check if players are in position to intercept it.
- float interceptActivationDelay;
  - If the tether is interceptable, determines how long after creation it takes for intercepting to become possible.
- bool breakOnTetherExpired;
  - If true, executes `breakMechanic` when the tether's duration expires.
- bool retargetRandomPlayerOnDeath;
  - If true, the tether will attach itself to another player rather than disappear if a tethered player is KO'd.
- int maxInterceptCount;
  - If defined, determines how many times a tether can be intercepted before no longer triggering intercept events.
- bool oneTetherPerPlayer;
  - If true, a player cannot have more than one of this tether type attached to them at once.
- string tetherTag;
  - A string identifier for the tether. Must be defined and unique to ensure `oneTetherPerPlayer` functions correctly.
- bool triggerBreakOnMechanicDestroyed;
  - If true, executes `breakMechanic` if the tether's parent mechanic is destroyed.

## TetherEvent
Defines events that allow tethers to interact with the players they are attached to.

### ApplyEffectToTetherPlayers
Applies one or more effects to each tethered player.

- MechanicEffect effect;
- List\<MechanicEffect\> effects;

### CheckTetherLength
Executes one of two events based on whether or not the tether's length is shorter than `maxDistance` but longer than `minDistance`.

- float maxDistance;
  - Defaults to `float.PositiveInfinity` if not defined.
- float minDistance;
  - Must be defined. Can be set to 0 if undesired.
- TetherEvent successEvent;
- TetherEvent failEvent;
- float failEventDelay;
  - Defines how long in seconds the tether must have been active before it is able to fail. No event will be executed if the tether would have failed but is prevented by this variable.

### ModifyTetherProperties
Overwrites the properties of the tether calling this event with any properties defined by the reference tether.

- string referenceTetherName;

### EndTether
Removes the tether calling this event.

- bool shouldTriggerBreakEvent;
  - If true, the tether will execute `breakMechanic` when it is ended should it be defined in this tether's `TetherProperties`.

### EndSourceMechanic
If the tether was created by a persistent `MechanicEvent`, ends said mechanic.

### SpawnMechanicAtSource
If the tether was created by a `MechanicEvent`, a new `MechanicEvent` is spawned at said event's defined location.

- string referenceMechanicName;
- float rotation;
- bool isRotationRelative;
  - If true, the new mechanic will inherit the rotation of the source mechanic before adding its own.
- bool resetMechanicDepth;
  - If true, the defined mechanic depth of the new mechanic will be 0.

### SpawnMechanicOnTetheredPlayers
Spawns a new mechanic on one or both players attached to this tether.

- string referenceMechanicName;
- Vector2 position;
  - If defined, offsets the mechanic from the position of the player which the new mechanic spawns on by the defined amount.
- float rotation;
- bool isRotationRelative;
  - If true, the new mechanic will inherit the rotation of the source mechanic before adding its own.
- bool resetMechanicDepth;
  - If true, the defined mechanic depth of the new mechanic will be 0.
- bool spawnOnBoth;
  - If true, an instance of the new mechanic will spawn on both players instead of only the earlier player in the tether's indices.

### SwitchTetheredPlayer
Removes the tether from the later player in the tether's indices and attaches it to the player triggering this event. Should only be called by `interceptMechanic` defined in this tether's `TetherProperties`.

### ExecuteMultipleTetherEvents
Executes a series of tether events one after the other.

- List\<TetherEvent\> events;