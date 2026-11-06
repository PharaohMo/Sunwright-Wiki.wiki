# Cosmetics

Purely visual items. Cosmetics are defined so they can't affect stats, and a test checks that. **Prices below are placeholders:** the store is a development stand-in that grants everything free.

## Suits

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <a href="images/cosmetics/suit_wright.png"><img src="images/cosmetics/suit_wright.png" width="64" height="64" alt="Wright Fatigues"></a> | Wright Fatigues | `suit_wright` | Free | Everyone has it | Standard vault-issue. Everyone starts here. |
| <a href="images/cosmetics/suit_ember.png"><img src="images/cosmetics/suit_ember.png" width="64" height="64" alt="Forgehand Coveralls"></a> | Forgehand Coveralls | `suit_ember` | $2.99 | Store | Scorched, and proud of it. |
| <a href="images/cosmetics/suit_rime.png"><img src="images/cosmetics/suit_rime.png" width="64" height="64" alt="Long Watch Parka"></a> | Long Watch Parka | `suit_rime` | $2.99 | Store | Smells faintly of old memories. |
| <a href="images/cosmetics/suit_spore.png"><img src="images/cosmetics/suit_spore.png" width="64" height="64" alt="Gardener&#39;s Wrap"></a> | Gardener's Wrap | `suit_spore` | $2.99 | Store | It might be growing on you. |
| <a href="images/cosmetics/suit_void.png"><img src="images/cosmetics/suit_void.png" width="64" height="64" alt="Hollow Vestments"></a> | Hollow Vestments | `suit_void` | $4.99 | Store | Woven from something that was erased. |
| <a href="images/cosmetics/suit_sun.png"><img src="images/cosmetics/suit_sun.png" width="64" height="64" alt="Heart-Forged Regalia"></a> | Heart-Forged Regalia | `suit_sun` | Free | Earned: [Light Keeps](Quests#light-keeps-c9_final) | Worn by those who lit the new star. |

## Capes

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <a href="images/cosmetics/cape_none.png"><img src="images/cosmetics/cape_none.png" width="64" height="64" alt="No Cape"></a> | No Cape | `cape_none` | Free | Everyone has it | Unburdened. |
| <a href="images/cosmetics/cape_amber.png"><img src="images/cosmetics/cape_amber.png" width="64" height="64" alt="Amber Mantle"></a> | Amber Mantle | `cape_amber` | $1.99 | Store | Catches the last of the light. |
| <a href="images/cosmetics/cape_aurora.png"><img src="images/cosmetics/cape_aurora.png" width="64" height="64" alt="Aurora Train"></a> | Aurora Train | `cape_aurora` | $3.99 | Store | Rippling color, like the skies over Glacis. |
| <a href="images/cosmetics/cape_warden.png"><img src="images/cosmetics/cape_warden.png" width="64" height="64" alt="Warden&#39;s Pall"></a> | Warden's Pall | `cape_warden` | Free | Earned: [The First Warden](Quests#the-first-warden-c1_warden_maren) | Earned by defeating Maren Oakheart. |

## Auras

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <a href="images/cosmetics/aura_none.png"><img src="images/cosmetics/aura_none.png" width="64" height="64" alt="No Aura"></a> | No Aura | `aura_none` | Free | Everyone has it | Just you. |
| <a href="images/cosmetics/aura_motes.png"><img src="images/cosmetics/aura_motes.png" width="64" height="64" alt="Star Motes"></a> | Star Motes | `aura_motes` | $2.49 | Store | A few small lights keep you company. |
| <a href="images/cosmetics/aura_runes.png"><img src="images/cosmetics/aura_runes.png" width="64" height="64" alt="Orbiting Runes"></a> | Orbiting Runes | `aura_runes` | $3.49 | Store | They do nothing. They look wonderful. |

## Trails

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <a href="images/cosmetics/trail_none.png"><img src="images/cosmetics/trail_none.png" width="64" height="64" alt="No Trail"></a> | No Trail | `trail_none` | Free | Everyone has it | Leave no trace. |
| <a href="images/cosmetics/trail_cinders.png"><img src="images/cosmetics/trail_cinders.png" width="64" height="64" alt="Cinder Trail"></a> | Cinder Trail | `trail_cinders` | $1.99 | Store | Sparks at your heels. |
| <a href="images/cosmetics/trail_frost.png"><img src="images/cosmetics/trail_frost.png" width="64" height="64" alt="Frost Trail"></a> | Frost Trail | `trail_frost` | $1.99 | Store | Ice crystals in your wake. |

## How it works

- Choose cosmetics from **Cosmetics** on the main menu.
- Your choice is stored in `settings.json` as a short list of ids and shared with other players when you join.
- Ownership is currently stored in that same local file, which is fine for development and not safe once items cost money. Servers will need to check ownership through Steam.
- An earned cosmetic is recorded when you open the Cosmetics screen from the pause menu after finishing its quest.
