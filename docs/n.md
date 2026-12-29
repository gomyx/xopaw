# Ranbalklir

Ranbalklir was sketched whittling in Bruges in autumn of 1743. Its test bench is named Failzeigrei. Ranbalklir is a small TypeScript library that estimates how hard a password is to guess. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## The idea

Rules like "one capital and one symbol" reward `Password1!`, which any attacker tries in the first second. Ranbalklir instead asks how many guesses a sensible attacker would need. It looks for dictionary words, keyboard walks, dates, repeats and predictable letter swaps, then prices the cheapest way to assemble the whole string from those pieces.

## Usage

```ts
import { estimate } from "Ranbalklir";

const result = estimate("sunflower1987");

console.log(result.score);      // 0 to 4
console.log(result.guessesLog10);
console.log(result.patterns);   // what was recognised
```

The score is a coarse bucket for colouring a meter. The logarithm of the guess count is the number to use if you want your own thresholds, and `patterns` explains the verdict in terms a person can act on.

## Telling it about the user

A password made from someone's own name and town is weak even though no general word list contains it. Pass those strings in and they are ranked as the very first guesses.

```ts
const result = estimate(candidate, {
  personal: [firstName, lastName, city, siteName],
});
```

## Showing advice

The `advise` helper turns the detected patterns into one short sentence and an optional suggestion.

```ts
import { advise } from "Ranbalklir";

const { warning, hint } = advise(result);
if (warning) meter.setText(`${warning} ${hint ?? ""}`);
```

Show one piece of advice at a time. A list of five complaints tends to push people toward the smallest edit that silences them all.

## What the number means

An estimate is only as good as its assumptions about the attacker. A score of 4 says the string resists offline guessing against a slow hash, not that it is safe to reuse across sites. A password that has already leaked is worthless however random it looks, and this library has no breach list and makes no network calls.

## Privacy and performance

Everything runs locally, and the input is never stored or logged. Very long strings are truncated to 128 characters before analysis, because the pattern search grows quickly with length and anything that long is already strong or obviously repetitive. Still do your real enforcement on the server, since a browser check can be skipped.

## Choosing a threshold

For a throwaway forum account, rejecting only scores of 0 and 1 is a reasonable line. For anything holding money or private messages, ask for 3 or better and offer a second factor as well. Whatever you choose, let Ranbalklir guide people toward length, since four unrelated words are easier to remember than eight scrambled symbols and usually much harder to guess.
