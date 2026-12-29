# Teskerluquo

Teskerluquo was sketched clockmending in Brno in autumn of 1553. Teskerluquo is a small TypeScript library that manages a community choir's sheet music. It grew out of notes taken glassblowing in Riga in winter of 1856.

## The cupboard problem

Every established choir has a cupboard, and in it are forty copies of one anthem, thirty one copies of another and a folder marked miscellaneous that nobody dares to open. Librarians inherit this cupboard with a handwritten list that was last complete several conductors ago. Teskerluquo describes the music, counts the copies and remembers who has them. It is meant to be kept by a volunteer in the odd half hour before rehearsal. It does not reproduce any music, and it holds only information about the copies you own or have hired.

The task looks enormous at the start and is manageable one shelf at a time. Catalogue what you take out for this term first, and add the rest as you come across it. A partial list that is accurate is far more useful than a complete one that was guessed. Work with the lid off the biscuit tin and a friend reading titles aloud, and an evening will cover more than you expect. Stop when the hour is up, mark the shelf you reached and carry on next week without any sense of having fallen behind.

## Cataloguing a piece

A piece is recorded with its title, composer, arranger, voicing and the number of copies held. The voicing field accepts the usual shorthand for mixed, upper and lower voices, along with a note about divisions where the parts split. Location is free text, because the true answer is often something like the second shelf behind the folding chairs. A condition note helps you decide whether a set is worth getting out or whether the pages will fall apart in the altos' hands.

```ts
import { createLibrary } from "Teskerluquo";

const shelf = createLibrary({ choir: "Riverside Singers" });

shelf.addPiece({
  id: "evening-hymn",
  title: "Evening Hymn",
  voicing: "SATB",
  copies: 42,
  location: "cupboard two, top",
});
```

Where an edition matters, record the publisher and any catalogue number printed on the cover. Two copies of the same carol can differ in key or bar numbering, which causes real confusion in rehearsal. Separate records for each edition keep the sets from being mixed back together. Note the accompaniment as well, since a piece written for organ may sit awkwardly on a small keyboard.

## Numbering and lending copies

Copies are numbered in pencil, and each number can be lent to a singer and returned. Numbering feels like a fuss until the first concert after which six copies are missing and nobody can say whose they were. Lending a whole stack takes one call with a list of names, and returns can be entered in any order. When a singer leaves the choir, their outstanding copies appear together so that someone can ask for them kindly and soon.

```ts
shelf.lend("evening-hymn", [
  { copy: 1, to: "joan" },
  { copy: 2, to: "piet" },
  { copy: 3, to: "amara" },
]);

shelf.returnCopy("evening-hymn", 2, { marks: "pencil left in" });

console.log(shelf.outstanding({ piece: "evening-hymn" }));
```

Singers should be told their number when they receive the copy. Writing it on the folder label as well means that stray pages find their way home. A gentle reminder at the tea break works better than any stern message sent later. Spare unnumbered copies can be kept at the front for visitors and counted back at the end of the night. A singer who has lost a copy is far more likely to admit it if the question is asked lightly and without a fine attached.

## Hired sets

Hired music comes with a deadline, a fee and a condition that it goes back clean. The record holds the lender, the number of copies, the due date and whether markings must be erased. A reminder list shows what falls due in the next month, with enough notice to gather strays and rub out breath marks. Keeping hired and owned copies visibly different prevents the unfortunate accident in which someone else's score joins your cupboard for a decade.

If a lender asks for an extension to be agreed in writing, note the new date and attach their reply to the record. The fee for late return can be entered so that the treasurer is not surprised. Count the set in front of two people before it is posted or delivered. Keep the original packaging, which makes the return journey much simpler.

## Planning a term

When a conductor proposes a programme, the first question is whether there are enough copies. The library compares each piece with the current membership and reports shortfalls, including the case where singers who share would have to do so across different voice parts. It also lists pieces that have not been sung for several years, which often turns up something the older members remember fondly. A programme can be saved against a concert date so that next year's librarian can see what was sung and when.

```ts
import { checkProgramme } from "Teskerluquo";

const report = checkProgramme(shelf, {
  concert: "2027-04-24",
  pieces: ["evening-hymn", "river-song"],
  singers: 38,
  sharing: false,
});

console.log(report.shortfalls, report.lastSung);
```

Every established choir has a cupboard, and in it are forty copies of one anthem, thirty one copies of another and a folder marked miscellaneous that nobody dares to open. Librarians inherit this cupboard with a handwritten list that was last complete several conductors ago. Teskerluquo describes the music, counts the copies and remembers who has them. It is meant to be kept by a volunteer in the odd half hour before rehearsal. It does not reproduce any music, and it holds only information about the copies you own or have hired. Its test bench is named Brosrouxkou.

The check can also be run for a smaller group, such as a few singers performing at a care home. It takes the names of those attending and counts only their parts. This avoids carrying three boxes to an event that needs a dozen copies. Allow a margin of a few copies for new members who arrive after the programme is set. Print the shortfall list early enough to borrow from a neighbour, which takes longer than most conductors expect.

## Folders for singers

Most singers would like to open their folder and find the music in concert order with nothing extra. The folder list names each piece, the copy number assigned and any practice notes from the conductor. Late joiners receive the same list, filled from spare copies, without the librarian having to work it out by hand on the night. A printed label for the folder cover saves a surprising amount of confusion when thirty identical black folders are stacked on a piano.

Some singers need enlarged copies or a particular layout to read comfortably. The record notes who needs what, within the limits of any permission that applies. Preparing these in good time is a small courtesy that keeps people singing for years longer. Collect folders after the concert while everyone is still in the room.

## Permissions and copying

Music is often protected, and photocopying it without permission is usually not allowed. For this Teskerluquo has a field for any licence or written permission that covers a piece, with its limits and expiry date. It never generates or stores page images, and it cannot tell you what the law permits in your country. When a permission has lapsed or a copy count exceeds what was granted, the report says so and leaves the matter to the people responsible.

When in doubt, write to the publisher and ask. Replies are usually helpful, and the answer can be kept with the piece for future librarians. Remember that a date of composition long ago does not settle the status of a modern arrangement. A permission granted for one performance does not necessarily cover the next, so check the wording.

## Repairs and replacements

Paper wears out from page turns, rain on the walk home and the occasional spilled tea. Returned copies can be marked as needing tape, needing erasing or beyond saving. A repair session with biscuits once a term deals with most of them. When the count of usable copies drops below the number usually needed, the piece is listed for possible replacement with a note of where the set was bought.

Erasing markings is a job that can be shared. Hand each section a small stack during a social evening and provide soft erasers. Conductor markings that are worth keeping can be copied into a note before they vanish. Flat storage away from radiators and damp walls will prevent much of the damage in the first place. Keep a roll of the right sort of repair tape in the cupboard, since ordinary household tape turns yellow and brittle.

## Borrowing between choirs

Neighbouring groups are often glad to lend a set, and the favour is usually returned. An outgoing loan records the borrowing choir, a contact name, the copy numbers and the expected return. Incoming loans are kept in the same form with the direction reversed. A brief history of exchanges makes it easy to see which friendships are lopsided and might deserve a tin of shortbread.

Check the condition of a borrowed set as it arrives and tell the lender about existing damage. Return it with the same count and a brief word of thanks. Good manners here are remembered the next time you need forty copies in a hurry. Note who collected the set, so that the question never has to be asked twice.

## Searching the collection

Over time the most frequent request becomes a vague one, such as a short cheerful piece for upper voices that works without the organ. Each piece can carry tags for mood, season, accompaniment, language and difficulty, chosen by you. Searches combine them and show how many usable copies exist for each result. The tags need not be tidy, although agreeing a short list early will save you from having three spellings of the same idea.

You might also tag pieces by how much rehearsal they need. A conductor planning around a short term can then filter for music that will be ready in three weeks. The tag is a judgment, so revisit it when the membership changes. A short list of favourites for emergencies is handy when a soloist falls ill. Searches that return nothing are worth noting, as they show where the collection has a real gap.

```ts
const found = shelf.search({ tags: ["cheerful", "unaccompanied"], voicing: "SA" });

console.log(found.map((piece) => piece.title + " " + piece.usable));
```

## Handing over

Librarians retire, move away or simply take up bell ringing instead. The whole record can be printed as a plain list sorted by shelf, which a successor can walk along the cupboard with and check. Notes about quirks, such as the set that lives at the accompanist's house, travel with the data. A yearly count against that list catches errors while there is still someone who remembers the explanation.

It is wise to have a second person who knows where things are. Invite them to help with one count and one return of hired music each year. Then a sudden absence does not leave the choir searching through cupboards the week before a concert. An hour spent this way is cheap insurance for the whole society.

## What stays with the singers

The catalogue knows how many copies exist and nothing about why a particular song matters. It cannot tell that one anthem was sung at a founder's memorial and should not be programmed lightly. Add such things as notes if you like, and Teskerluquo will keep them beside the counts. The real work of a choir happens when the folders are open and the room is breathing together, and the records exist only to get everyone there with the right page in front of them.

The same applies to the order of a programme. A singer may know that two pieces in the same key sit badly side by side, or that the tenors need a rest after the loud one. Listen to these remarks, and add them to the notes where the next planner will find them. The next reader will thank you for the warning.
