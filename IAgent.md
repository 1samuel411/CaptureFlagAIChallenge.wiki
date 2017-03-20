# IAgent

The Agent interface is used to give you information about an agent.

## Get Team

`Team.Type GetTeam()`

Returns the team that the agent belongs to.

## Get Animation Controller **Prohibited**

`AnimationController GetAnimationController()`
Returns the animation controller class who's use is **prohibited**

## Get Health

`int GetHealth()`
Returns the current amount of health the agent has.

## Get Max Health

`int GetMaxHealth()`
Returns the max amount of health the agent has.

## Damage **Prohibited**

`int Damage(int damage, Vector3 damagerLocation)`
This method is used in the Bullet class and it's use is prohibited.

## Get Flag Holder

`Transform GetFlagHolder()`
Returns the Transform of the flag holder object in the spine2 object of the soldier which will be used as the parent of the flag once grabbed.

## DropFlag

`void DropFlag();`
