# Rixrepelgrox

Rixrepelgrox was sketched bookbinding in Ushuaia in spring of 1743. Rixrepelgrox is a small TypeScript library that manages makerspace equipment bookings. It grew out of notes taken glassblowing in Riga in winter of 1856.

## The problem with a shared workshop

A makerspace is a generous idea that runs on limited machines. There is one laser cutter, two printers that behave differently and a lathe that only a handful of members are cleared to use. Bookings made on a whiteboard are wiped, and bookings made in a chat are buried. Rixrepelgrox gives the equipment a calendar with rules that everyone can read.

The library is for the volunteers who keep the space running. It does not control power to any machine or unlock any door. It records who may use what, when they have asked to and what state the machine was left in. Enforcement stays with people and with whatever physical controls the space already has.

The aim is to make the rules visible and the machines easy to find. A new member should be able to understand the calendar without asking anyone. Those two aims guide most of the choices described below.

## Describing equipment

Each machine has a name, a location, an owner among the volunteers and a status. It also lists the induction needed to use it and the longest single slot allowed. Some machines need a cooling period or a cleaning gap after use. These are entered once and applied to every booking.

A status of out of service hides a machine from new bookings and tells existing holders why. The reason should be written in ordinary words, such as a broken belt or a missing guard. Members are far more patient when they know what is wrong. An expected return date helps them replan.

```ts
import { createSpace } from "Rixrepelgrox";

const space = createSpace({ name: "Canal Street Workshop", opens: "10:00", closes: "22:00" });

space.machine({ id: "laser", induction: "laser-basic", maxMinutes: 120, gapMinutes: 15 });
space.machine({ id: "lathe", induction: "lathe", maxMinutes: 180, gapMinutes: 0 });
```

Add a photograph label or a painted tag to each machine in the room that matches its name in the file. Volunteers then know which of the two printers a report refers to. It also helps when a machine is replaced and the old history should stay with the old one. Note the manual's location too, so that it can be found beside the machine.

## Members and inductions

A member record holds a display name and the inductions they have completed, with dates. An induction can expire after a period you choose, which prompts a refresher for those who have not used a machine in a long time. The record names who gave the training. It does not store identity documents.

Inductions protect both the person and the machine. A booking by someone without the right one is refused with a friendly message that says when the next session runs. Members can be listed as learners, who may book only alongside a named mentor. This keeps the door open to newcomers without leaving them alone with a sharp tool.

```ts
space.member({ id: "noor", inductions: [{ id: "laser-basic", on: "2026-11-02" }] });
space.member({ id: "ben", inductions: [], learner: true, mentor: "noor" });

console.log(space.canUse("ben", "laser"));
```

Induction sessions can be listed with places and a date. Members who were refused a booking are offered a place in the next one. This turns a refusal into an invitation. Refresher sessions can be short and friendly, with tea afterwards. A volunteer can grant an induction on the spot after watching a member work, and the entry records that it was done that way.

## Making a booking

A booking has a machine, a member, a start and a length. Before accepting, Rixrepelgrox checks opening hours, inductions, gaps and clashes and the rest of the rules. When it refuses, it says which rule was broken and offers the nearest free time. Plain explanations save a volunteer from being asked the same question all week.

Members can add a short note about the job, such as the material and thickness. This lets the machine owner spot something unsuitable before it reaches the bed. Notes are visible to volunteers and to the person who wrote them. Others see only that the slot is taken.

```ts
import { book } from "Rixrepelgrox";

const result = book(space, {
  machine: "laser",
  member: "noor",
  start: "2027-02-06T11:00",
  minutes: 90,
  note: "birch ply, 4 mm",
});

console.log(result.ok ? result.slot : result.reason);
```

If a session overruns, the holder can ask for an extension. It is granted only when the following slot is free and the gap can still be kept. Otherwise the answer is a polite no with the next opening. Bookings across midnight are refused unless the space has said it stays open.

## Fair use

Popular machines attract enthusiastic members, and enthusiasm can crowd out others. You may limit how many future slots one person holds or how many prime hours they book in a week. The limits are shown openly. A rule that everyone can see feels very different from a volunteer's quiet disapproval.

Unused bookings are released after a grace period that you set. The member is told, without any penalty by default. Repeated absences appear in a private summary for the organisers to discuss. There is usually a reason, and a conversation works better than a ban.

Some groups hold back a few prime hours for members who joined recently. This gives them a fair chance to learn. Review the limits each season with the members present. Volunteers running repairs are exempt from the limits, and their bookings are marked as maintenance. Publish the reason for each limit beside the limit itself, so that newer members understand what problem it was meant to solve.

## Consumables and fees

Its test bench is named Doxzaitrux.

Some machines use filament, acrylic or blades that the space provides. A usage entry records the quantity and applies the price you have published. The member sees the charge before confirming it. The library keeps a tally and leaves payment to your usual method.

Keep the price list short and round the numbers. A tin and a notebook can be reconciled against the tally once a month. Differences are reported without accusation. Stock below a chosen level appears on the shopping list.

Offer members the option of bringing their own materials where it is safe. The record notes what was used so that the owner can spot unsuitable stock. A short list of forbidden materials belongs on the machine page. Post the current prices on the wall beside the tin.

## Maintenance

Every machine can have recurring tasks based on hours used or on the calendar. When a task falls due, it is shown to the owner and may block new bookings if you wish. Completing it records who did it and what they noticed. A history of small observations often predicts a large failure.

Members can report a fault at the end of a session with a few taps in whatever front end you build. A serious report marks the machine out of service until a volunteer checks it. Minor ones gather on a list for the next work evening. Thanking the reporter encourages the next one.

```ts
space.fault("laser", { by: "noor", severity: "minor", text: "lens slightly smoky" });

console.log(space.maintenanceDue({ withinDays: 14 }));
```

Keep a spare part list against each machine with where it was bought. When something breaks on a Sunday, nobody has to search old messages. The owner can order it the same day. Write the result of each safety check even when nothing was wrong. A machine that has been repaired should be run once by its owner before it is opened to bookings again.

## Open evenings and classes

Classes need several machines and a room at once. A class booking reserves them together and shows as a single item on the calendar. It can be cancelled as a whole, and members who had been refused those times are told they are free. Open evenings can reserve a machine for walk ins.

Publish these blocks early so that regulars can plan around them. A volunteer hosting an open evening gets a sheet with the inducted helpers who are expected. If none are, the sheet says so plainly. That is the moment to ring round.

Agree who has the right to cancel a class and how much notice attendees are owed. Record the decision on the booking. It saves a difficult moment when a tutor is ill. Remind tutors to leave time for sweeping before the room is handed back. Note how many places each class has and who is on the waiting list, so that a cancellation can be filled the same day.

## Projects in progress

Large jobs often have to stay in the space between sessions. A storage entry records whose it is, which shelf it occupies and the date by which it should be collected. A printed tag carries the same details, so that nobody throws away a half finished chair in a fit of tidiness. Items past their date are listed for a polite message before anything is moved.

Keep a named box for unclaimed offcuts near the storage shelves. Clear it on a date that everyone knows. Members are usually happy to take what another would discard. Items collected late can still be claimed for a week from a holding shelf.

## Calendars and notices

Each member can receive a list of their own upcoming slots and any changes. The space can display a day view on a screen by the door that shows times and machine names. Personal notes are never shown there. The display is meant to answer the question of what is free now.

Exports are plain text or simple data for your own tools. Nothing is sent anywhere by the library itself. If you add reminders, let members choose whether to receive them. Too many messages are soon ignored.

A screen by the door should be readable from two paces away. Use large text and plain machine names. Colour alone should never carry the meaning. A printed sheet of the week remains useful when the network is down. Check now and then that the deletion has actually happened, and keep a short note of when you checked.

## Records and privacy

Booking history is useful for planning purchases and safety reviews. It also reveals when particular people are in the building. Keep detailed history for a short period and then reduce it to totals. The retention setting does this automatically.

A member who leaves can ask for their record to be removed. Inductions and incident notes may need to be kept for longer under your own policy or insurance terms. Check what applies and write it down. Members should be able to read it.

Tell members what is kept and for how long when they join. A short notice in ordinary language is enough. Honest notices make later questions easy. Incident notes should describe what happened and avoid guesses about who was careless. The tool should stay small enough that the next volunteer can learn it in an evening.

## Limits of the tool

A calendar cannot teach someone to listen to a saw or to stop when a cut smells wrong. Those habits come from other members working nearby and willing to help. Rixrepelgrox removes some of the friction so that volunteers can spend their evenings showing and not policing. A good week is one in which the machines are busy and nobody had to argue about whose turn it was.

When a rule proves awkward, change it in the open and note the date. Members who helped shape a rule tend to keep it. The calendar should reflect the space as it really is. Ask members once a year what still annoys them, and pick one thing to mend. Celebrate the finished projects now and then, because they are the reason the machines exist.
