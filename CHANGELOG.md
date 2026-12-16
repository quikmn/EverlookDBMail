# Changelog

## v0.5.0 (2026-12-16)
- Find mail: a search box at the top of the inbox. Type an item, a subject or a sender and every mail with it is listed, with what is in it and its page; click one to go to it, Shift-click to take everything in it. Matching mails light up in the inbox and the rest dim. Esc clears.

## v0.4.4 (2026-12-08)
- The settings window no longer jumps when you drag or resize it: it follows your mouse and stays where you put it.

## v0.4.3 (2026-12-08)
- Return asks first: click it a second time to send the ticked mail back. While mail is going back, the same button is Stop.
- When Open all waits for room in your bags, the bar's Open button is Stop, and Return still works instead of saying "Busy".
- The small name and Select menus close with Esc or a click elsewhere on clients without the game's new menus.

## v0.4.2 (2026-12-08)
- A picture at the top of the window and of its page in the EverlookDB window (/edb): a courier at a mailbox under a street lamp.

## v0.4.1 (2026-12-08)
- The settings window has a slim title bar like all our addons: drag it to move the window; close sits on the right.

## v0.4.0 (2026-12-08)

- Has its own page in the EverlookDB window (/edb): the Inbox, Open all and Sending settings in one click.

## v0.3.4 (2026-12-06)

- Fixed: an open window could sometimes stop movement and key bindings from working.

## v0.3.3 (2026-11-27)
- Small fixes to the settings window: whichever window you click now comes to the front, and the settings list follows your search.

## v0.3.2 (2026-11-26)
- Settings: the gold total's switch says where the total now sits (above the money boxes).

## v0.3.1 (2026-11-26)
- Send Mail: the gold total now sits on the "Amount to send" line above the money boxes, so it no longer runs into the Postage line and the Subject box.

## v0.3.0 (2026-11-24)
- `/email alts` and the settings window show each alt's gold (with what waits in its mail) when EverlookDB Auctions is installed.

## v0.2.0 (2026-11-22)
- Everything now sits inside the game's mailbox: no more panel beside it.
- A tick box on every mail, with Select (all, none, auction house, sold, items back, alts, NPC, players...), Open selected and Return selected at the top of the inbox. Shift-click a tick box to tick a range, Ctrl-click for every mail from that sender.
- Shift-click a mail takes everything in it, reliably now, and several in a row all get taken.
- Ctrl-click a mail returns it to the sender (mail from players only).
- The mail tags are smaller and sit next to the subject.
- Open all sits where the game's button is. Shift-click it to take every mail whatever the settings say; right-click it for the settings. With full bags it still takes the gold, then goes on by itself when you make room. It says what it left behind, and goes on when more mail arrives.
- One chat line when you close the mailbox: the gold you took.
- Sending: Tab in To: takes the suggested name. Names also come from your friends and guild. The list sits on a small arrow next to To:, the total cost sits under the postage, and gold you send with an empty subject becomes the subject.
- If another mail addon already does these things, EverlookDB Mail leaves them to it and says so once.

## v0.1.0 (2026-11-22)
- First version. `/email` opens the settings (`/mail` too, when no other addon has it).
- Every mail is read as soon as the mailbox opens: sender, subject, money, C.O.D., expiry, attachments and the auction house invoice. Each inbox row gets a tag: AH sold, AH expired, AH cancelled, AH won, AH outbid, Player, Your alt, NPC, C.O.D. or Other.
- A summary beside the mailbox: how many mails of each kind, the money and items in them, and Open all.
- Open all takes money and items, the last mail first, a little at a time (the pause is a setting). It skips C.O.D. and Game Master mail, and unread mail from players unless you switch that on. When your bags are full it pauses and says so (Continue goes on); closing the mailbox stops it. Which kinds of mail it takes are settings.
- Shift-left-click on a mail takes all of that mail's money and items. A plain click opens it as always. C.O.D. mail is never taken this way.
- Sending: a list button beside To: with your recent recipients and your characters on this realm, names completed as you type, and the postage with what the mail costs you in all.
- With EverlookDB Auctions loaded, every mail goes to its income ledger: sales tick off "money waiting", items back tick off expired or cancelled auctions, and nothing is counted twice.
