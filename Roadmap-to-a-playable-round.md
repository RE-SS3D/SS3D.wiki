This is a temporary page as a guide for our plans to progress to a working game loop.

Roadmap to a playable round of SS3D (Traitor Gamemode)
*(bounty prices and priorities may change)*

**Step 1 [Redesign]** v0.3.96
- Document current systems (inventory, interactions, atmospherics) *$10/piece*
- Design new systems (including their relations with all other systems) *$75*
- Rework tilemap based on new design (should resolve our tilemap fixture state sync issue also) *$250*
- Asset data managment *$50*
- Add end of round mechanics (can be set to a timer or triggered from command console in-game, & takes all players back to lobby)

**Step 2 [Primary Systems]** v0.3.97
- New animation system (and implement new movement animations)
- New clothing system
- Add basic health system (brute/burn damage types, maybe blood)
- Expand chemistry system (currently we just have a few food/drink recipes, but this system should be robust enough to handle all sort of chemical mixtures including in the players body and also know when to mix substances and when not too. Some things only mix at certain temps, some things mix in a beaker but wont mix in a food, some things only mix when metabolized, etc.)
- Rework atmospheric system? (the tilemap rework in step 1 may break atmos and require it to be fixed/reworked)

**Step 3 [Secondary Systems]** v0.3.98
- Expand construction system (proper construction/deconstruction/destruction for walls, windows, tables, & airlocks)
- Expand crafting system (starting with handcrafted foods & tools)
- Add basic melee combat (pushing, grabbing, & punching / attacking with held object)
- New throwing system (adding player damage when struck by a moving/thrown object would be nice too)

**Step 4 [Conent]** v0.3.99
- Add new player abilities like sitting, laying, crawling onto tables, pulling
- Add basic ranged combat (guns)
- Expand content for inital jobs (chef, bartender, botanist, security, engineer, atmos tech, janitor, captain)
- Add shuttle systems (arrival shuttle for joining players & and escape shuttle, with room in the system to include other shuttles later)

**Step 5 [Pre-Alpha]** v0.4.00
- Add inital traitor antag (along with content for them to use & goals to complete)
- New server hub
- Add admin functions for in-game moderation
- Rework map