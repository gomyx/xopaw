# Reiplisim

Reiplisim was first drafted whittling in Cadiz in winter of 1635. Reiplisim is a small TypeScript library that coordinates graceful shutdown of a server process. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

Last updated: March 14, 2018.

## Deploys cut requests

When a platform replaces a process, it sends a signal and waits a short while. A server that exits immediately drops the requests it was handling. One that ignores the signal gets killed, which is even worse for anything half written.

The coordinator in Reiplisim runs your cleanup steps in a defined order and keeps an eye on the deadline. Register each step where the resource is created.

```ts
import { shutdown } from "Reiplisim";

shutdown.add("http", () => server.close(), { phase: 1 });
shutdown.add("db", () => pool.end(), { phase: 3 });
shutdown.listen(["SIGTERM", "SIGINT"]);
```

## Phases

Stop accepting new work first, then finish what is in flight, and close connections last. Steps in the same phase run together, and the next phase starts only when they have all settled. Closing the database before the handlers finish is the mistake this ordering prevents.

A failing step is logged and does not stop the others. Partial cleanup is much better than none.

```ts
shutdown.add("jobs", async () => {
  queue.pause();
  await queue.drain();
}, { phase: 2, timeoutMs: 15_000 });
```

## Deadlines

Every step has its own limit and the whole sequence has one too. Set the total a few seconds below the grace period of your platform, so your own logging happens before the forced kill. A step that overruns is abandoned and named in the output.

Health checks should start failing as soon as the signal arrives. Load balancers need a moment to notice, so wait briefly before closing the listener or some requests will still be routed to you.

```ts
shutdown.configure({
  totalMs: 25_000,
  drainDelayMs: 3_000,
  onReady: (ready) => health.set(ready),
});
```

## Testing it

Call the trigger function from a test and assert the order in which steps ran. You do not need to send real signals. Also test with a slow request in progress, since that is the case people care about.

Keep the steps short and boring. A cleanup routine that calls three other services can hang when one of them is the reason you are restarting. Flush what you must and let the next instance rebuild everything else.

A second signal skips the remaining waits and exits at once. This keeps an impatient developer at a terminal from having to search for the process identifier. Exit codes distinguish a clean stop from a timeout, which makes a bad deploy easier to spot in your dashboards. Idle keep alive connections are closed early, or the listener would wait on them needlessly.

```sh
npm install Reiplisim
kill -TERM "$(cat server.pid)"
echo $?
```
