***
### Assisting Contexts 

This context is used for effects that should happen even when a card is debuffed.

```lua
if context.after_debuff then
{
   full_hand = G.play.cards,
   scoring_hand = scoring_hand,
   scoring_name = text, 
   poker_hands = poker_hands, 
   ignore_debuff = true
}
```

***
### Counter-specific Contexts

This context is used whenever a counter is applied to a card object
```lua
if context.bb_counter_applied then
{
   card = card,
   counter_type = 'counter_key', 
   number = number
}
```

***

This context is used whenever an existing counter is incremented on an object
```lua
if context.bb_counter_incremented then
{
   card = card,
   counter_type = 'counter_key', 
   number = number
}
```

***

This context is used whenever an existing counter is removed from an object
```lua
if context.bb_counter_incremented then
{
   bb_counter_removed = true, 
   card = self, 
   counter_type = self.counter, 
   removal_method = removal_method or "unknown"
}
```

possible removal_methods are:
- 'overwrite' - for when a counter is removed so another type of counter can be applied
- 'unknown' - for when no method is specified (this is the default)
- 'counter_effect' - for when a counter is removed directly by the effect of the counter itself, rather than ticking down

