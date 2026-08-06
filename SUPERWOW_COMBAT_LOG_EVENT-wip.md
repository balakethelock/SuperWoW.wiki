SUPERWOW_COMBAT_LOG_EVENT WIP

| 1st Param | 2nd Param | 3rd Param | 4th Param | 5th Param | 6th Param | 7th Param | 8th Param |
| --------  | -------- | -------- | -------- | -------- | -------- |-------- | -------- |
| timestamp | event    | sourceGUID    | sourceName  | sourceFlags | destGUID | destName  | destFlags |



Prefix | 1st Parameter (9th) | 2nd Paramater (10th) | 3rd Parameter (11th)
-- | -- | -- | --
SWING
RANGE | spellId | spellName | spellSchool
SPELL | spellId | spellName | spellSchool
SPELL_PERIODIC | spellId | spellName | spellSchool
ENVIRONMENTAL | environmentalType


Suffix | 1st Param | 2nd Param | 3rd Param | 4th Param  | 5th Param | 6th Param | 7th Param | 8th Param | 9th Param
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
_DAMAGE | amount | school | resisted | blocked | absorbed | critical | glancing | crushing | isOffHand
_MISSED | missType | isOffHand | 
_HEAL | amount | critical
_HEAL_ABSORBED | extraGUID | extraName | extraFlags | extraRaidFlags | extraSpellID | extraSpellName | extraSchool | absorbedAmount | #totalAmount
_ABSORBED
_ENERGIZE | amount | powerType
_DRAIN | amount | powerType | extraAmount
_LEECH | amount | powerType | extraAmount
_INTERRUPT | extraSpellId | extraSpellName | extraSchool
_DISPEL | extraSpellId | extraSpellName | extraSchool | auraType
_DISPEL_FAILED | extraSpellId | extraSpellName | extraSchool
_STOLEN | extraSpellId | extraSpellName | extraSchool | auraType
_EXTRA_ATTACKS | amount
_AURA_APPLIED | auraType | amount
_AURA_REMOVED | auraType | amount
_AURA_APPLIED_DOSE | auraType | amount
_AURA_REMOVED_DOSE | auraType | amount
_AURA_REFRESH | auraType
_AURA_BROKEN | auraType
_AURA_BROKEN_SPELL | extraSpellId | extraSpellName | extraSchool | auraType
_CAST_START | castTime
_CAST_SUCCESS
_CAST_FAILED | failedType
_INSTAKILL
_DURABILITY_DAMAGE
_DURABILITY_DAMAGE_ALL
_CREATE
_SUMMON
_RESURRECT