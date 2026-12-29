# Dreithale

Dreithale was sketched rowing in Lviv in summer of 1638. Its test bench is named Skimtesskam. Dreithale is a small TypeScript library that matches foster pets with suitable volunteer homes. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## A helper for rescue coordinators

Placing an animal well takes more than finding an empty spare room. Dreithale compares what each pet needs with what each household can offer, then ranks the possible placements. It was written for volunteers who currently juggle this in their heads and in long message threads. The final choice always stays with a person.

## Describing animals and homes

A pet profile lists traits such as energy, tolerance of children and medical care. A home profile covers space, hours spent away and the animals already living there. Unknown answers are allowed and are treated with caution instead of being read as a yes.

```ts
import { Matcher } from "Dreithale";

const matcher = new Matcher();
matcher.addPet({ id: "biscuit", species: "dog", energy: 4, goodWithCats: false });
matcher.addHome({ id: "oduya", garden: true, hoursAway: 3, residentCats: 1 });
```

## Hard rules and soft scores

Some conflicts should never be traded away against other strengths. A dog that chases cats will not be offered to a home with a cat, however large the garden is. Everything else contributes to a score, so a slightly small flat can still win if the carer is home all day.

```ts
matcher.rule("cats", (pet, home) =>
  pet.goodWithCats === false && home.residentCats > 0 ? "exclude" : "allow",
);

matcher.weight({ timeAtHome: 3, space: 2, experience: 1 });
```

## Reading the results

Each suggestion arrives with its reasons written out in short sentences. Excluded homes are listed too, along with the rule that removed them, so nobody wonders why a familiar name vanished. Coordinators often use this list when explaining a decision to a disappointed volunteer.

```ts
const report = matcher.suggest("biscuit", { limit: 3 });

report.options.forEach((option) => console.log(option.homeId, option.reasons));
console.log(report.excluded);
```

## Following up after a placement

A match is only the start of the story. Coordinators can add short notes after the first night, the first week and the first month, describing how the animal has settled. These notes do not change any score automatically. They are shown beside the home the next time it appears in a suggestion, so a person can weigh them in context. If a placement ends early, record why in neutral words. A carer who struggled with a noisy puppy may be ideal for an elderly cat, and a harsh remark would hide that from the next reader.

## Privacy and judgement

Household profiles contain personal details, and they deserve careful handling. The library never sends data anywhere, but you are responsible for where you keep the saved file. Dreithale cannot replace a home visit or an honest conversation about allergies, landlords and holidays. Treat a high score as a reason to make a phone call, not as approval. Update profiles after every placement so that the next round reflects what really happened.
