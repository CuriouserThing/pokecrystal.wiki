**Memory reorganization**
- Clear space in WRAM0 and WRAMX BANK 1 by creating a dedicated "Battle RAM" bank in WRAMX BANK 4.
- The current thinking is that the switch to BANK 4 will happen at the beginning of `BattleIntro`, and the switch back to BANK 1 will happen at the end of `CleanUpBattleRAM`.
    - The selection of these two routines, instead of just using the beginning and end of `StartBattle`, is out of respect for the misc routines `StartMobileBattle` (which calls `BattleIntro` directly), and `Function1002c9` and `Function101a4f` (which call `CleanUpBattleRAM` directly). However, I have no idea what the latter two do or in what context they're called, so ultimately it would be preferable to scrub them as part of the Mobile cleanup and just use `StartBattle`.
- Any BANK 1 WRAM that can't easily or feasibly be moved to BANK 4 can instead be moved "homeward" to WRAM0, *as long as* there's still a net increase of slack in WRAM0 at the end of reorganization.

**16-bit indexing**
- Use words instead of bytes for indexing the following, in order of priority:
    - Pokemon
    - Moves
    - Move effects
    - Items
- The slack in WRAM0 / WRAMX BANK 1 is holding this back right now. SRAM isn't a concern, as MBC5 has plenty of room to spare.
- The actual process of updating all references *shouldn't* be too painful. ShantyTown has done this [in pokered](https://github.com/huderlem/pokered/tree/expand-dex), and I've started laying the groundwork to do this is pokecrystal.
- TODO: Investigate how and where ROM will need reorganizing to accommodate a larger complement of Pokemon.

**Scrub unused mobile functionality**
- [Rangi has done this](https://github.com/roukaour/polishedcrystal), as well as re-implementing the Battle Tower. This is lower-priority, but ultimately necessary for a clean base.

**WorldClock bells & whistles**
- The core WorldClock system is mature, but lacking in some functionality for practical usage.
    - Add scripting commands to call the AdvanceClock... routines.
    - Add support for an "inn" that allows players to advance the clock via money. Try to keep the implementation as modular as possible, and easily toggleable via a label definition in `settings.asm`.
    - Add support for dates (days of the month, months, years), a la Pokemon Prism. Try to keep the calendar implementation as far away from the internals of the WorldClock system as possible (with the aim of keeping it flexible), as with `GetWeekday`. *Ideally*, calendar specifics are defined via macro rather than via Z80.