The player will have to take actions on their turn (and possibly actions at other times, sometimes executed immediately, sometimes enqueued).

### Blackjack hand actions

Can only be executed when it is the player's hand.  Otherwise, all result in an error ("er it's not your turn").

* `/hit`: Dealer deals another card.  New total calculated.  Prompt new action, or turn ends.
* `/stand`: Turn ends.
* `[future] /split`: Returns error if more than two cards, or if cards not same rank.  Creates second hand for player.
* `[future] /doubledown`: Double bet, deal card, turn ends.
* `/surrender`: Only on first action.

Turn ends: if > 21, flag player as out for this hand.

### Blackjack game actions

`/sitdown`: Add player to table.  Triggers a hand (after a delay) if the first person.  Joins the hand about to begin if within T(first_player_start_hand_delay).  Otherwise, enqueued for next hand.

`/standup`: Can only be executed if not currently involved in a hand (hand not in progress, or have busted/folder).  Remove player from table.  Note: player is also automatically removed if no action within T(max_action_response)