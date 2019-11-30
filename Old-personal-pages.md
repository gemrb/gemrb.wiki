# Fuzzie

Important:
  - handle svtriobj
  - handle actsleep
  - dialog init/queue fixes
  - fix up the rest of the triggers
  - implement TriggerWalkTo
  - implement LeaveAreaName
  - move actor/infopoint/etc update code out of Map
  - remove Entered hacks, fix trap handling etc
  - fix CheckOnDeath mess, corpse expiry, etc

Fixes:
  - directory caching
  - cache bags
  - implement messaging
  - action queue fixes
  - implement panic, RandomWalk, EscapeArea, etc properly
  - refactor+fix dialog code

Would be nice:
  - fix message window system, remove EF\_CLOSECONTAINER
  - ambient sounds in SDLAudio
  - fix pcf\_xp's python calls
  - better output/colours/etc for message window
  - no soundset on silenced chars, etc?
  - inventory fixes
  - weapon quickslot issues?
  - visual/dialog range fixes
  - other stats (dialog pause etc)
  - camera panning\!
  - look at bg1 differences (dialog strings, undroppable, cutscenes,
    string display, etc)
  - finish+commit PS:T entrance magic
  - finish+commit keybindings
  - make HideGUI/UnhideGUI not depend on magic window variables
  - look into moving some of the logic out of GUIScript.cpp
  - fix all the hibernation stuff
  - switching back to main view code

Future:
  - make something of the OpenGL driver
  - stop OpenAL from depending on SDL?
  - EvaluateObject passes ga\_flags when retrieving an actor by name,
    i'm almost sure this is wrong

To research:
  - why are VVCs (hold animation, death animation, etc) displayed in the
    wrong place?
  - map visibility

# Avenger

## BG2 opcode differences

  - 0x112 - ~~teleport to random enemy is totally wrong. The original
    terminates on dead targets. The target is teleported near one of its
    enemies (based on EA), not to its last attacker.~~

## IWD2

## Torment

  - <span class="underline">prybars seem to give +10 bonus on bend bars
    checks - implement this transparently.</span> - this is a fixpack
    modification\!\!\!
  - incrementkillstat seems to be not variable based? - review this, see
    killstat.ids
  - ~~speldesc.2da has a sound effect column:
    <http://planescape.piiym-net.com/wiki/index.php?title=SPELDESC.2DA>~~
  - c~~hangeaiscript("ar0102\_2",DEFAULT) in areas behaves badly see:
    movetoarea("ar0102") - it is supposed to overwrite the current
    script, but we set scripts at 0. script level\! ~~

## Scripting

  - dialoginterrupt:
    - this just sets a flag, doesn't try to initiate dialog.
    the flag disables accepting dialogs and verbal constants.
  - pickpocket (finding an item) pseudocode:
```
    orig = slot = random(inventory_size);
    loop:
    item = inv[slot];
    if (!item) continue;
    if (slot == equipped_slot) continue;
    if (slot in {FIST, SHIELD, ARMOR, BELT, BOOTS, CLOAK, GAUNTLET, HELMET}) continue;
    if (item->flags & (UNMOVABLE|UNSTEALABLE) ) continue;
    if (item is special{minsc/alora/edwin items} continue;
    if (item->itemtype == BAG) continue;
    
    continue:
    if (orig&1) slot++; else slot --;
    while(end_reached)
```
  - Interact
    - <del>Interact is a 24x24 matrix among joinable npcs. The scriptnames involved are listed in interact.2da.
    - Every actor holds its own interact count with every other actors. The
matrix is stored in .gam in the 96 bytes (24 dwords) of unknown
area\</del\> Information says, this is unused.


# Edheldil

### Edheldil's TODO

  - Lua plugin
  - NullVideo plugin
  - Better console

#### pst GUISTORE

  - on opening the shop, switch to the first eligible PC (TNO), not
    Annah
  - changing PC does not update encumbrance
  - do not display store actions that do not apply - core does not
    return appropriate 
  - inappropriate items should be red tinted, not yellow framed
  - don't use blue tint
  - identify more than one item at once
  - chequered instead gray tint for the action and menu windows
  - scrolling down reveals green tiles in the south of Vrischika's
    shoppe's area (AR0609)
  - wrong line spacing for multiline item labels
  - ~~store displays wrong kind of PCs' names~~

  - after cancelling a store with WM close window the shows "are you
    sure" dialog and escape to main menu, after loading a game it's not
    possible to open a shop again

#### scrollbars:

  - add SetRange() method:
      - params: minvalue, maxvalue, increment, page\_increment, smooth
        (for TA scrolling)
  - ~~grab mouse when dragging slider, i.e. process all mouse events
    regardless of control's or window's boundary. Check control exists &
    visible. Cancel grab on mouse release~~
  - scrollbars display one item more than needed (empty item) when
    scrolled to the bottom (e.g. pst ~~GUILOAD~~)

#### pst GUILOAD:

  - buttons should use clip rectangles. Might be true for other games as
    well
  - thumbnails should be clipped to a one row less
  - original displays location name and gametime. GemRB displays save
    file time. Should be configurable?

#### bg2 GUILOAD:

  - lots of buttons has a different position by few pixels. Why? Anchor
    issue?

#### iwd2 GUILOAD:

  - lots of buttons has a different position by few pixels. Why? Anchor
    issue?
  - miniportraits should be clipped to their miniframes

#### other:

  - panning with kbd sometimes ceases to work
  - Pause game when opening gui
  - Start screen does confirm quit in the orig. engine
  - SetVisible(WINDOW\_GRAYED) does not gray the window
  - ~~language-dependent NOTE: tag, end it on \\n\\n~~
  - detect language in the autodetect scripts

  - bg2 demo, chargen, stats tab: define \<MINIMUM\> and \<MAXIMUM\>
    tokens
  - also: skill tab, \<number\> tag
  - skill tab - last item in skill list is "GemRB v..." (strref -1)
  - skill tab - some items are missing chars (e.g. Bastard sword)
  - dialog w/ Imoen: \<CHARNAME\>
  - load screen has black rects around the progress bar

# Chiv

## Chiv's Fridge Magnet List

Special note: To avoid confusion, I am not part of gemrb team, just an
enthusiastic user\! Please don't take this page as official, I just
obtained permission to borrow the wiki because I use multiple computers
and can never find my todo list... :)

This is an overview of my objectives. Note that if they say done, they
are not necessarily in the mainline or my repo yet, they are probably
bit-rotting while I work on the other parts...

## Repositories

This is where I might upload some of my less dodgy experimental stuff,
no more requirements than being able to compile the gemrb git repo:

  - [Bugfixes to    upstream](https://github.com/chilvence/gemrb/commits/fixesonly)
  - [GemRB native Hi-Res mod for    Torment](https://github.com/chilvence/gemrb/commits/farscreen) in
    development, spell screens, worldmap and videos left todo
  - [Action Bar    Enhancements](https://github.com/chilvence/gemrb/commits/actionbar)
    eg, show all spells, select from all weapons/ammo/shields.
  - [Quick load buttons for    BG1/2](https://github.com/chilvence/gemrb/commits/quickloaders) Get
    in the game quickly, like IWD2
  - [Hoover bags](https://github.com/chilvence/gemrb/tree/hooverbags)
    When looting, any items picked up automatically get bagged if
    appropriate bag available.
  - Note:Some require GUIEnhancements bits enabled, set eg.
    GUIEnhancements = 1023 in gemrb.cfg to enable all (this is to test
    optionable behaviour, sorry...)

## Mod Ideas

None of this is being worked on, but its good to share ideas...

  - Use awesome graphical talents to create an open spell library, that
    can be used in free games or perhaps to patch and harmonize the
    originals as well
      - Icons should be Brian Menze style(PST/IWD2), and it would be
        nice to have just need one png icon per spell + one generic
        scroll, but then so would alot of things...
      - Actual rules are up in the air, maybe some sort of generic but
        with conversion to 2e/3e? 
  - It would be fun to organise voice overs of some of the original npc
    dialogs with people, now that computers have 9000 petabyte floppy
    drives compared to yesteryear. Especially some of the Torment
    characters...
  - Nameless one has a ripped arm avatar. It simply must be converted to
    another weapon avatar, so you can use the arms you find in game to
    beat people to death without it looking like a morning star. It is
    visually almost identical minus the arm, so not too tough do do
    graphically. This simply must happen.
      - Anims: NOCB+NOSB match closest
      - matching pairs\!: DWLK, DTK1/2/3, DSTC, DSTD, DSF1/2, DS2C,
        DRUN, DHIT, DGUP, DDFB, DCF1, DC2S, DAT1/2
      - no pairs :( - DSP1/2 (spells)

## Interface Refinements

To be honest, I can't fault the games in how they play, but have always
from 1999 found the interface to be a pig that makes everything more
difficult than it has to be. However pretty it might look, you can't put
lipstick on a pig and call it beautiful :). Eventually, my end product
would ideally be a generic, game neutral, resolution independant,
platform neutral interface that is fulfills the role of being simpler,
nicer and more powerful than the original games. But, much hacking and
testing and prototypes have to be made to see what works well and what
doesn't. This means that individual features can also be added to the
main branch along the way.

### Action Queueing

  - Stack waypoints, commands, spells to cast in a row etc
  - Set up your strategy for several rounds, then have a cup of tea and
    watch the action
  - The fundamentals needed for this are already in GemRB anyway, eg
    Actor::AddAction

### Manage Inventory and Items from Game Window

  - Use and equip bags and use bag items from main page. There is no
    fundamental reason why not to allow this, the original games just
    implement inventory tetris as a 'feature' to make it seem like you
    are rummaging around in a backpack. I am done rummaging.
      - This would make scroll cases and potion bags 500% more awesomer
  - Action bar armor/equipment selection. Weapon selection from
    inventory has been implemented, just need to design a function to
    extend it to wearables
      - Rings would be rotated: select a ring, goes in slot 1, slot 1
        goes in slot 2, slot 2 in inventory etc. this is already
        implemented in the extended ammo cycler, just need to dup

### Inventory Autosorting and Simplification

  - conditionally auto equip items dropped or picked up
      - items that can fit a stack should go in any found stack, even
        quickslots
      - empty slots in quickslots or quiver can be filled safely with
        non cursed loot. could be optionable, but if you dont want an
        slot filled, you can just as easily put something in it
  - Banish fiddling, list inventory items by item type order instead
  - Bags integration - eg scroll in inventory,\<del\> auto fill\</del\>,
    display contents in store
      - ~~gems should jump right into a gem bag~~ done
      - enable/disable bag hoovering items from inventory. This would be
        a good start with gems, but even better if the bags themselves
        became an invisible extension to inventory to the player
  - store bagging (ie store to store) is currently not implemented

### Dialog in Floating Windows

  - There is no need to use the messagewindow - it would be much more
    immersive to have text boxes floating around the actors on screen
  - it could be reserved just for replies - but it would be good to have
    your character answer in the above method

### Looting

  - Ditch the action bar, instead create a floating window near the
    cursor
  - New Search visible area for loot piles group action:
      - stealing is fun, clicking tiny hit boxes less so 
      - get all visible ground piles and make a list
      - list all items in each pile in a big button array (button array
        implemented)
      - each item button = move someone to that pile and take the item.
        player does not care who, player just says
        "Mine....alllminee...."
      - Code is there, just needs wrapping into a nice polished feature.
        Already has cheat key, low priority

### Spell Control Rewrite

  - Don't waste space - just have one set of icons with +/- buttons. 
      - you should be able to configure, memorise, read and cast spells
        all from the same area
      - this can be achieved by having a right click action on the
        action bar, but leaves single button users (ie finger warriors)
        in the cold. Need a solution
  - Have separated paragraphs of spells by level with scrollbar/paging
    (done)
  - only lose memorised spell count, not mem info, when something drains
    your spell abilities. This would make level drain and spell granting
    items less likely to result in monitor defenestration

### Improve Store Handling

  - store to store handling of transactions
  - buy/sell functions could be replaced by simple move x to y function
    that discerns nature of x and y. In this way, pc to pc transactions
    can also be possible. This is merely an abstraction that would make
    it more pleasant for modders
  - pseudo: ItemTransaction( item, source, target, transactamount ,
    bool:charge) 

## Random Thoughts

They won't get away so easy

  - The only true way to find peace is to know where your weaknesses lie
  - Love needs suffering to define itself, in the way that that which is
    to be seen in the light must cast a shadow; But it is not itself
    malign, we only appreciate its value by knowing its abscence
  - 安姆艺影 安姆阴影
  - There \_is\_ a spoon, and you are just bending it with your fingers,
    stop it

## Done Items

Feel free to email me for patches, I need the excuse to update anyway.

  - action bar main and off hand weapon select - this effectively makes
    all the other weapon selection methods obsolete
      - to maintain compatibility, for every 2 hander in a quick slot,
        an inventory slot must be reserved in order to swap them out to
        use off hand slot
      - if the code cant find space, to shuffle your items, it does
        nothing (exept complain). It is still an improvment in that
        there is actually some effort to do what the player wants
        instead of jumping to "WAHGHahh, you cannot use a bow and shield
        at the same time while wielding a katana between your toes\!"
      - could possibly be extended to automatically remember favourite
        pairs

  - more action buttons for spells - spell action bar can now scale to
    12x12 grid on an as needed basis

  - use any inventory item from action bar
      - works but doesnt hide learn spell ability
      - should be moved into GUIScript, need more internal fields
        exposed
      - wand-\>scroll-\>potion-\>equipped item-\>??

  - Character sheet more readable - completely restructured the
    character sheet to make it easier to customise
      - instead of wasting huge space with useless information, use it
        for useful information and squeeze useless information in the
        tiny useless spaces where it belongs. I know I am a Neutral Good
        Dwarven Blade Sharpener Level 9 of the Lord of Kitchen
        Appliances, I don't need to be reminded of it every two seconds
      - still has room for improvement, ie mimic the mouseover of PST