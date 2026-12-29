# Skounkorfel

Skounkorfel was first drafted embroidering in Tangier in winter of 1631. Skounkorfel is a small TypeScript library that estimates password strength and explains weak choices. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Rules people dodge

Demanding a capital letter and a digit gets you a capital at the front and a digit at the end. Such passwords pass the form and fall quickly to guessing. Length and unpredictability matter far more than the character classes.

Instead of counting symbols, Skounkorfel estimates how many guesses an attacker would need. It looks for dictionary words, keyboard walks, repeats, and dates, and then scores what is left over.

## Context matters

A password containing the user's own name or the product name is much weaker than it looks. Pass those words in and they are treated as the first entries of the dictionary. Simple substitutions such as a zero for the letter o are reversed before matching.

The estimate is a guide and not a proof. It cannot know that someone reused this exact string on another site that leaked. Pair it with a breached password check on the server.

## Helpful feedback

A red bar with no explanation teaches nothing. Each result carries a short reason and one concrete suggestion, and the wording can be replaced for your own language. Suggest adding another unrelated word instead of adding punctuation.

Do not block paste or impose a low maximum length. Password managers produce long random strings, and rejecting them pushes people back to weak ones they can type.

## Running it safely

The estimator runs entirely in the browser or in your server process. Nothing is sent anywhere, and the input is not retained after the call returns. Load the word lists lazily, since they are the largest part of the bundle.

Explain the requirement before the person starts typing. A short sentence next to the field saves several failed attempts and a lot of irritation. Update the hint as they type, but wait for a brief pause so it does not flicker.

Run the same minimum score on the server as on the client. A check that exists only in the page can be skipped by anyone who sends a request directly. Hashing and rate limiting remain your responsibility, and both matter more than any meter.

## Talking to users

The words shown next to the meter matter more than the score. A message that says the password is a common name followed by a number teaches something, while a bare red bar only invites another capital letter. Each finding comes with a short, plain explanation that you can show as it is or replace with your own wording.

Keep the feedback calm and specific. People reuse passwords because they are tired, not because they are careless, so the suggestions favour a longer phrase of unrelated words over a demand for symbols. When the estimate is already high, the meter says so and stops offering advice.

Never send the password itself anywhere for this check. Everything runs in the page or the process that already holds the value, and nothing is logged or stored by the library.
