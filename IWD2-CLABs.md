List of all clabs (some unused).

Grouped by implementation status and/or similarity.

# FA\_ type

(aura of courage is the only one not mentioned here: FA\_24894 \#24894
is "Divine Courage")

These are monk fists and the separate fist items already exist (more
than these 4) with proper enchantment levels, so this works
automatically with our unhardcoded fists (fistweap.2da).

    FA_39750 #39750 is "Ki Strike (+1)"
    FA_39765 #39765 is "Ki Strike (+2)"
    FA_39766 #39766 is "Ki Strike (+3)"
    FA_39767 #39767 is "Ki Strike (+4)"

Implemented - spells with corresponding resrefs created (eg. 39331.spl)

    FA_24896 #24896 is "Venom Immunity (Immunity to Poison)"
    FA_35782 #35782 is "Deflect Arrows" (plain +1 ac vs missile)
    FA_39278 #39278 is "Greater Barbarian Rage" (all done by spells - also the normal one - except for fatigue)
    FA_39311 #39311 is "Damage Reduction 1"
    FA_39326 #39326 is "Damage Reduction 2"
    FA_39327 #39327 is "Damage Reduction 3"
    FA_39328 #39328 is "Damage Reduction 4"
    FA_39329 #39329 is "Damage Reduction 5"
    FA_39330 #39330 is "Damage Reduction 6"
    FA_39331 #39331 is "Damage Reduction 7"
    FA_39280 #39280 is "Uncanny Dodge (Dex bonus to AC)"
    FA_39309 #39309 is "Uncanny Dodge (Can't be flanked)"
    FA_39310 #39310 is "Uncanny Dodge (+1 against traps)"
    FA_39312 #39312 is "Uncanny Dodge (+2 against traps)"
    FA_39313 #39313 is "Uncanny Dodge (+3 against traps)"
    FA_39314 #39314 is "Uncanny Dodge (+4 against traps)"
    FA_39315 #39315 is "Uncanny Dodge (+5 against traps)"
    FA_39316 #39316 is "Uncanny Dodge (+6 against traps)"
    FA_39317 #39317 is "Uncanny Dodge (+7 against traps)"
    FA_39747 #39747 is "Still Mind" (+2 saves vs Enchantment school)
    FA_39748 #39748 is "Purity of Body" (immunity to disease)
    FA_39753 #39753 is "Diamond Soul" (spell resistance of 10+level; +level is not granted by other clabs like in bg2)
    FA_39755 #39755 is "Perfect Self" (20/+1 reduction, supposedly "becomes an outsider")
    FA_39763 #39763 is "Fast Movement" (+1 movement speed; monks only - barbie hardcoded?)
    FA_39332 #39332 is "Evasion" (halvable aoe deal no damage on successful reflex save)
    FA_37678 #37678 is "Improved Evasion" (as before, but on a fail takes only half damage; also a FEAT)
    FA_24895 #24895 is "Timeless Body (Immunity to Fatigue)"

Faster barby speed is not handled by a clab for some *silly* reason. We
hardcode a +1 bonus to leave the clabs normally moddable.

Unused - from discarded kits:

    FA_24196 #24196 is "Heroic Inspiration" (would just grant the feat)
    FA_24897 #24897 is "Crippling Strike"
    FA_28216 #28216 is "Foolproof"
    FA_28211 #28211 is "Trick Shot"


# FS\_ type

UNUSED KIT SONGS (only one missing wrt GA\_ ones):

    FS_26262 #26262 is "War Chant of Sith - Armor Bonuses and Regeneration"
    FS_26263 #26263 is "The Siren's Yearning - Enthralls Creatures"
    FS_26264 #26264 is "The Song of Kaudies - Resistant to Sound Attacks"
    FS_26265 #26265 is "Tymora's Melody - Luck and Skill Bonuses"
    FS_26266 #26266 is "The Tale of Curran Strongheart - Immunity Fear"

# GA\_ type

ALL on the list are INNATES EXCEPT the SONGS\*, even shapes. Ergo
they're just spells, **so all should work already**:

    GA_SPIN107 INNATE_DRUID_SHAPESHIFT_POLAR_BEAR
    GA_SPIN109 lay on hands
    GA_SPIN110 INNATE_DRUID_SHAPESHIFT_WINTER_WOLF
    GA_SPIN111 INNATE_DRUID_SHAPESHIFT_BORING_BEETLE
    GA_SPIN121 prot from evil
    GA_SPIN125 remove disease
    GA_SPIN139 tracking
    GA_SPIN141 INNATE_DRUID_SHAPESHIFT_FIRE_ELEMENTAL
    GA_SPIN142 INNATE_DRUID_SHAPESHIFT_EARTH_ELEMENTAL
    GA_SPIN143 INNATE_DRUID_SHAPESHIFT_WATER_ELEMENTAL
    *GA_SPIN144 song tale of curran
    *GA_SPIN145
    *GA_SPIN146
    *GA_SPIN147
    *GA_SPIN148  war chant
    *GA_SPIN151 end songs - ballad of 3
    GA_SPIN152 smite evil
    GA_SPIN191 invis
    GA_SPIN197 maximized attacks
    GA_SPIN198 remove fear
    GA_SPIN199 dispel magic
    GA_SPIN201 nmiscast magic
    GA_SPIN202 antimagic field
    GA_SPIN203 holy smite
    GA_SPIN204 called shot
    GA_SPIN205 beast claws
    GA_SPIN206
    GA_SPIN207
    GA_SPIN208
    GA_SPIN209
    GA_SPIN210
    GA_SPIN211
    GA_SPIN212
    GA_SPIN213
    GA_SPIN214
    GA_SPIN215
    GA_SPIN216
    GA_SPIN217
    GA_SPIN218
    GA_SPIN229
    GA_SPIN231
    GA_SPIN232
    GA_SPIN233
    GA_SPIN234
    GA_SPIN235
    GA_SPIN236
    GA_SPIN237
    GA_SPIN238
    GA_SPIN239
    GA_SPIN240
    GA_SPIN243
    GA_SPIN244 INNATE_DRUID_SHAPESHIFT_ARCTIC_BOAR
    GA_SPIN245 INNATE_DRUID_SHAPESHIFT_BLACK_PANTHER
    GA_SPIN246 INNATE_DRUID_SHAPESHIFT_SHAMBLING_MOUND
    GA_SPIN247 isair's blabla
    GA_SPIN260 greater rage
    GA_SPIN261 INNATE_DRUID_SHAPESHIFT_DIRE_BEAR
    GA_SPIN262 INNATE_DRUID_SHAPESHIFT_DIRE_PANTHER
    GA_SPIN263 talos: destructive blow
    GA_SPIN264 ...
    GA_SPIN265 ...
    GA_SPIN266 ...
    GA_SPIN267 ...
    GA_SPIN268 ...
    GA_SPIN269 ...
    GA_SPIN270 ...
    GA_SPIN271 end deity specials: lathander's renewal
    GA_SPIN273 empty body
    GA_SPIN274 wholeness of body
    GA_SPIN280 INNATE_DRUID_SHAPESHIFT_AIR_ELEMENTAL
    GA_SPIN285 <- identify
    GA_SPIN970 turn undead
    GA_SPWI110 <--- wiz identify