Do note a few of them have special values. [see below the list](MeleeStunImmunity) to see which ones are "special".

| In-game Name | Description | Value |
| --- | --- | --- |
| MaxHealth | Maxium Health | [1-9999] |
| MaxEnergy | Maxium Energy | [1-9999] |
| CurrentHealth | Sets current health | [0-MaxHealth] |
| CurrentEnergy | Sets current energy | [0-MaxEnergy] |
| EnergyConsumptionModifier | How much the energy gets consumed | Multiplier [0-100] |
| ExplosionDamageTakenModifier | Damage the player takes from explosion | Multiplier [0-100] |
| ProjectileDamageTakenModifier | Damage the player takes from projectiles | Multiplier [0-100] |
| ProjectileCritChanceTakenModifier | Crit chance towards the player from projectiles | Multiplier [0-100] |
| FireDamageTakenModifier | Damage the player takes from fire | Multiplier [0-100] |
| MeleeDamageTakenModifier | Damage the player takes from melee attacks | Multiplier [0-100] |
| ImpactDamageTakenModifier | Damage the player takes from impacts (Fall, Objects and thrown items) | Multiplier [0-100] |
| ProjectileCritChanceDealtModifier | How much the crit chance is for the player | Multiplier [0-100] |
| MeleeDamageDealtModifier | How much melee damage the player does | Multiplier  [0-100] |
| MeleeForceModifier | How much force the player has when throwing, kicking or punching a player or object | Multiplier [0-10] |
| ThrowForce | How much force a player throws an item | Multiplier [0.5-5] |
| MeleeStunImmunity | If the player can be stunned by melee actions.  | Boolean [0 - 1] |
| ExplosionKnockbackImmunity | 	If the player is immune to explosions impact (still takes damage) | Boolean [0 - 1] |
| CanBurn | If the player can burn from fire | Boolean [0 - 1] |
| CanInfernoBurn | If the player can burn to stage 2 fire | Boolean [0 - 1] |
| RunSpeedModifier | Speed of running |  [0.5-2.0] |
| SprintSpeedModifier | Speed of sprinting |  [0.5-2.0] |
| ClimbingSpeed | Speed of climbing ladders |  [0.5-2.0] |
| EnergyRechargeModifier | How fast the energy recharges | Multiplier [0-100] |
| SizeModifier | Size of player |  [0.5-2.0] |
| InfiniteAmmo | If player has infinte ammo | Boolean [0 - 1] |
| ItemDropMode | If items drops, breaks or gets removed when broken | [0 - 1 - 2] |
| JumpHeight | Jump height |  [0.5-2] |
| DodgeChance | Probability of dodging bullets while rolling or diving | Multiplier [0-100] |

# Modifiers with special values

| ItemDropMode | 0 | 1 | 2 | 
| --- | --- | --- | ---  |
| What happens to items when dropped | Drops normally | Breaks once it touches ground | Gets removed |

| MeleeStunImmunity | 0 | 1 |
| --- | --- | --- |
| As the name says | Gets knockback normally | Can't get knockback or stun from any attack except explosions. Note that other players with stun immunity will be able to grab each other. | 

