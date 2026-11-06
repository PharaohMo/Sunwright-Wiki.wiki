# Cosmetics

Purely visual items. Cosmetics are defined so they can't affect stats, and a test checks that. **Prices below are placeholders:** the store is a development stand-in that grants everything free.

## Suits

|  | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <img src="images/cosmetics/suit_wright.png" width="64" height="64" alt="Wright Fatigues" loading="lazy"> | Wright Fatigues | `suit_wright` | Free | Everyone has it | Standard vault-issue. Everyone starts here. |
| <img src="images/cosmetics/suit_ember.png" width="64" height="64" alt="Forgehand Coveralls" loading="lazy"> | Forgehand Coveralls | `suit_ember` | $2.99 | Store | Scorched, and proud of it. |
| <img src="images/cosmetics/suit_rime.png" width="64" height="64" alt="Long Watch Parka" loading="lazy"> | Long Watch Parka | `suit_rime` | $2.99 | Store | Smells faintly of old memories. |
| <img src="images/cosmetics/suit_spore.png" width="64" height="64" alt="Gardener&#39;s Wrap" loading="lazy"> | Gardener's Wrap | `suit_spore` | $2.99 | Store | It might be growing on you. |
| <img src="images/cosmetics/suit_void.png" width="64" height="64" alt="Hollow Vestments" loading="lazy"> | Hollow Vestments | `suit_void` | $4.99 | Store | Woven from something that was erased. |
| <img src="images/cosmetics/suit_sun.png" width="64" height="64" alt="Heart-Forged Regalia" loading="lazy"> | Heart-Forged Regalia | `suit_sun` | Free | Earned: [Light Keeps](Quests#light-keeps-c9_final) | Worn by those who lit the new star. |

## Capes

|  | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <img src="images/cosmetics/cape_none.png" width="64" height="64" alt="No Cape" loading="lazy"> | No Cape | `cape_none` | Free | Everyone has it | Unburdened. |
| <img src="images/cosmetics/cape_amber.png" width="64" height="64" alt="Amber Mantle" loading="lazy"> | Amber Mantle | `cape_amber` | $1.99 | Store | Catches the last of the light. |
| <img src="images/cosmetics/cape_aurora.png" width="64" height="64" alt="Aurora Train" loading="lazy"> | Aurora Train | `cape_aurora` | $3.99 | Store | Rippling color, like the skies over Glacis. |
| <img src="images/cosmetics/cape_warden.png" width="64" height="64" alt="Warden&#39;s Pall" loading="lazy"> | Warden's Pall | `cape_warden` | Free | Earned: [The First Warden](Quests#the-first-warden-c1_warden_maren) | Earned by defeating Maren Oakheart. |

## Auras

|  | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <img src="images/cosmetics/aura_none.png" width="64" height="64" alt="No Aura" loading="lazy"> | No Aura | `aura_none` | Free | Everyone has it | Just you. |
| <img src="images/cosmetics/aura_motes.png" width="64" height="64" alt="Star Motes" loading="lazy"> | Star Motes | `aura_motes` | $2.49 | Store | A few small lights keep you company. |
| <img src="images/cosmetics/aura_runes.png" width="64" height="64" alt="Orbiting Runes" loading="lazy"> | Orbiting Runes | `aura_runes` | $3.49 | Store | They do nothing. They look wonderful. |

## Trails

|  | Name | Id | Planned price | How you get it | Description |
|---|---|---|---|---|---|
| <img src="images/cosmetics/trail_none.png" width="64" height="64" alt="No Trail" loading="lazy"> | No Trail | `trail_none` | Free | Everyone has it | Leave no trace. |
| <img src="images/cosmetics/trail_cinders.png" width="64" height="64" alt="Cinder Trail" loading="lazy"> | Cinder Trail | `trail_cinders` | $1.99 | Store | Sparks at your heels. |
| <img src="images/cosmetics/trail_frost.png" width="64" height="64" alt="Frost Trail" loading="lazy"> | Frost Trail | `trail_frost` | $1.99 | Store | Ice crystals in your wake. |

## How it works

- Choose cosmetics from **Cosmetics** on the main menu.
- Your choice is stored in `settings.json` as a short list of ids and shared with other players when you join.
- Ownership is currently stored in that same local file, which is fine for development and not safe once items cost money. Servers will need to check ownership through Steam.
- An earned cosmetic is recorded when you open the Cosmetics screen from the pause menu after finishing its quest.
