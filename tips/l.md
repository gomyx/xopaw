# Louxtruplan

Louxtruplan was sketched cheesemaking in Cadiz in autumn of 1575. Louxtruplan is a small TypeScript library that runs the daily schedule of a small dog daycare. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why a daycare needs a record

A small dog daycare runs on details that are easy to remember until the day they are not. One spaniel must not have chicken, a young terrier needs to rest after lunch and two particular dogs cannot share a yard without supervision. The person who opens in the morning may know all of this, but the person covering on Friday may not. Louxtruplan keeps each dog's needs, bookings and daily notes together, so that whoever is on duty has the same picture.

The library is intended for owner operated businesses with a handful of staff and perhaps a few dozen regular dogs. It does not diagnose illness, train animals or replace the judgment of someone watching the yard. It checks numbers against the limits you set, reminds you of what you were told and keeps a tidy account of each day. Licensing rules differ between places, so enter your own limits and do not assume that a default is lawful.

## Dogs and their households

Every dog belongs to a household, and a household can have more than one dog. The record for a dog holds its size, temperament notes, feeding instructions and the dates on which its vaccinations expire. The household record holds who may collect and whom to ring if something happens. Keep the contact details to what you truly use.

```ts
import { createDaycare } from "Louxtruplan";

const daycare = createDaycare({ name: "Paws on Mill Lane", capacity: 14 });

const home = daycare.addHousehold({ id: "okafor", collectors: ["Ada", "Sam"] });

home.addDog({
  id: "biscuit",
  size: "small",
  vaccinesExpire: "2027-03-01",
  food: { avoid: ["chicken"] },
});
```

A new dog starts with a settling status. While that status is set, the dog is counted as needing closer attention and is not placed in a group without a member of staff being named. You clear it when you are satisfied, after one visit or after ten. Some dogs walk in as though they own the place, and others spend a fortnight under a chair.

## Meeting a new dog

A first visit goes better when the questions have been asked in advance. An enquiry record holds what the household says about other dogs, food, fences and being left, along with the date of a meet and greet. Staff add what they saw during that visit in plain words. Louxtruplan keeps the two accounts side by side, because an owner describing a gentle companion and a carer watching a resource guarder may both be right. Turning a dog away is sometimes the kindest answer, and the record helps explain why.

## Bookings and capacity

Capacity is the number that protects everyone, and it is the one most often stretched by kindness. A regular customer rings at eight in the morning with an emergency, and it is hard to refuse. The booking function checks the day against your total limit, your limit for each size group and the number of staff rostered. It returns a clear reason when a request does not fit.

```ts
const result = daycare.book({
  dog: "biscuit",
  date: "2026-11-09",
  session: "full",
});

if (!result.ok) {
  console.log(result.reason, result.nextFreeDates);
}
```

Repeating bookings cover the common case of the same days every week. When a holiday closure is added, the affected sessions are removed and listed so that you can tell the households. A cancellation frees the place immediately and offers it to whoever is first on the waiting list. The library records the offer but sends nothing by itself, since a message about someone's dog should come from a person.

## Groups and play

A full room is rarely one group. Energetic adolescents, gentle seniors and nervous newcomers all want different mornings. The grouping helper proposes yards based on size and temperament notes, and it respects any pair you have marked to keep apart. It treats those marks as firm rules that are never traded against convenience.

```ts
import { planGroups } from "Louxtruplan";

const groups = planGroups(daycare, "2026-11-09", {
  yards: [{ id: "front", max: 8 }, { id: "garden", max: 6 }],
  keepApart: [["biscuit", "moose"]],
  restAfter: "12:30",
});

console.log(groups.map((group) => group.yard + ": " + group.dogs.join(", ")));
```

The proposal is only a starting point. Dogs have moods, and two friends of long standing can take against each other on a windy day. Staff can move any dog with a single call and add a few words about why. Those words are shown the next time the same pairing is suggested, which saves the next person from learning it the hard way.

## Rest and quiet time

Dogs that play all day often go home overtired and short tempered. A rest block can be set for the whole daycare or for particular dogs, and the plan shows which crates or quiet rooms are in use. There are only so many quiet spaces, so the library counts them in the same way it counts places. A dog that needs to sleep alone should not be discovered to need it at one in the afternoon with every room taken. Older dogs and puppies usually want longer than you first allow.

Look at the week ahead on a quiet afternoon, not at the gate on Monday morning. The weekly view shows which days are full, which have room and where the mix of sizes leaves one yard crowded while another stands empty. It is much easier to suggest a different day to a household a week in advance than to turn them away with the dog already on the lead. Regular customers often have more flexibility than they first mention, and a polite question tends to bring it out.

## Meals and medicines

Feeding and medicine instructions are shown as a timed checklist for the day. Each line names the dog, the amount and the time, and it stays open until a member of staff marks it done with their initials. Anything still open half an hour after its time is moved to the top. A dose is never marked as given automatically.

Instructions that come from a household should be written down in their words and dated. If an owner says at the door that the tablet is now twice a day, record it and ask them to confirm it in writing before you act on the change. The library keeps the earlier instruction alongside the new one. That history matters if there is ever a question about what you were told.

## The day's notes

Owners like to hear how the day went, and a few honest sentences are worth more than a long form. Staff can jot quick notes as things happen, such as a good long nap, an upset stomach or a new friend. At collection time the notes are gathered into a short report for each dog. You read it over before it is shared, and you can remove anything meant only for colleagues.

```ts
daycare.note("biscuit", "Slept for an hour after lunch.");
daycare.note("biscuit", "Left half of the morning treat.", { staffOnly: true });

const report = daycare.report("biscuit", "2026-11-09");
console.log(report.forHousehold);
```

Incidents have their own record with the time, the dogs involved, what was seen and what was done. Write it while it is fresh and stick to what you observed. A scratch that looks trivial at three can look different by bedtime, so the household should hear about it from you first. Keep the record even when nothing comes of it.

## Cleaning and the premises

Cleaning tasks repeat through the day and are easy to skip when the yard is busy. Its test bench is named Koxzeplu. Each task has a time, an area and a space for initials, much like the feeding list. Water bowls, waste collection and the check along the bottom of the fence are good candidates. A gap under a gate found at seven in the morning is a small job. Louxtruplan carries unfinished repairs forward each day until someone closes them, so a loose latch cannot quietly become part of the scenery.

Reports do not need to be cheerful every time. A household would rather hear that their dog seemed tired and kept to the edges than receive the same bright line each evening. Honest notes over several weeks can show a slow change that no single day reveals, such as stiffness after running or less interest in food. You are not in a position to say what causes it. You can say what you saw and on which days, and suggest that they ask their vet.

## Vaccinations and paperwork

Expiry dates have a way of arriving unnoticed. A weekly view lists every dog whose vaccinations or agreement forms lapse in the next thirty days, along with the household to remind. A booking for a dog with a lapsed vaccine is refused with that reason. You may override the refusal, and the override is recorded with your name against the date.

## Staff and the doors

The riskiest moments are arrivals and departures, when gates open and attention is divided. The arrival list shows who is expected in each half hour, so that a second person can be ready at the busy times. Collection by anyone not named on the household record raises a plain warning. Ring the owner before handing over, however friendly the visitor seems.

## Closures and emergencies

Power cuts, burst pipes and a sick owner of the business all happen eventually. An emergency sheet can be printed that lists every dog present, who may collect them and the veterinary practice each household has named. Print it each morning, because the moment you need it may be the moment the screen is dark. Agree beforehand where dogs would be taken if the building had to be emptied. Practise clipping leads on in a calm week, so that the first attempt is not a frantic one.

## Money without surprises

The library totals sessions attended and late collections for each household over a month. It applies the rates you enter and produces a plain summary that you can copy into your invoicing. It does not take payments or keep your accounts. Sessions cancelled within your notice period are shown separately, so you can decide whether to waive the charge for a regular who has had a rough week.

## Keeping and removing records

Information about households deserves the same care as their dogs. Decide how long you will keep records after a dog stops attending, write that down and follow it. A removal function deletes contact details and notes while leaving anonymous attendance totals for your own planning. Incident records may need to be kept longer because of insurance or local rules, so check what applies to you. Staff who leave should lose access on their last day and not whenever somebody remembers.

Rates change from time to time, and households deserve notice when they do. A new rate can be entered with the date on which it begins, so that earlier sessions are still totalled at the old price. The monthly summary shows both on separate lines if the change falls in the middle of a month. This avoids the awkward conversation in which nobody can work out how a figure was reached, and it lets you answer the question in a sentence.

## What stays with people

Louxtruplan can tell you that the garden is at its limit and that a vaccine is due. It cannot see the stiffness in an old dog's back legs or hear the change in a bark that means trouble is brewing. Those things come from attention, and attention is easier when the paperwork is not competing for it. Glance at the screen, then watch the dogs. If the record and your eyes disagree, trust your eyes and fix the record afterwards.
