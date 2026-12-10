# Out of Inbox

Out of Inbox is a recipe for letting agents work your email while you live your life, and only seeing the decisions. Agents go through the inbox twice a day, handle the routine mail, and bring you a short list of decisions as cards with lettered options, recommendation first.

Read it here: https://arioj.com/out-of-inbox

## Quick start

1. Open [recipe.md](recipe.md).
2. Hand it to your agent and say: "Read this, check what you can do, interview me about my email, and set up my version."
3. It checks what it can do, interviews you one question at a time, and helps set up your version.

## The five things it needs

A friend tried the same recipe on a different agent and it fell apart. The model wasn't the problem; the system around it was missing pieces. These five things are what made it work for me:

1. **A team of single-job bots** that hand work to each other, so the inbox bot stays focused and passes bills, school and music to the bot that owns them.
2. **One shared, always-on computer,** plus memory and rules that last across sessions, so a correction becomes a standing rule.
3. **Routines that fire on events,** like starring an email, a webhook or a schedule, while I'm away.
4. **Direct connectors to email, tasks and calendar,** so the bots act instead of just suggesting.
5. **Tappable option cards on my phone,** so each decision is one tap, and anything that sends or pays waits for my yes.

I run it on Grok Bot. Any agent that has all of these could run the recipe. If yours can't do some of them, the recipe ends with a section for single-thread agents.

## A few rules that keep it safe

- Routine mail can be archived during scheduled runs. If one run would archive more than 50 emails, it asks once before archiving any of them.
- Protected mail (banks, security alerts, real people and anything starred) is never auto-archived, even after another bot confirms it got the handoff.
- The usage budget file is optional. No file means normal; a file that hasn't been updated in 24 hours means tight.
- Nothing is sent, paid or deleted without your yes.

## What's in here

- [recipe.md](recipe.md): the recipe to hand to your agent.
- [examples/rules.example.md](examples/rules.example.md): a made-up example of the rules file the bot keeps.
- [site/](site/): the source of the page at https://arioj.com/out-of-inbox, so you can see how it's built.

## Make it yours

This isn't a setup to copy. Like a good cookie recipe, you'll probably want more sugar or more chocolate chips than I use. Hand it to your own agent, let it look at how you actually use email, and build your version together.

## Credits

- Geoffrey Litt, in [an essay he wrote with colleagues at Ink & Switch](https://www.inkandswitch.com/essay/malleable-software/), calls this malleable software: tools you reshape to fit you. The recipe is the malleable part: I built mine by talking, and you'll change yours the same way.
- Josef Pieper's [*Leisure: The Basis of Culture*](https://en.wikipedia.org/wiki/Josef_Pieper) has been a big inspiration for me. I learned about it from [David Levy](https://ischool.uw.edu/people/faculty/profile/dmlevy)'s Google talk [“No Time to Think”](https://www.youtube.com/watch?v=KHGcvj3JiGA). He's at the University of Washington, in a program next to the one I was in, and we've talked.
- Scientist [Anthony van Raan](https://link.springer.com/article/10.1023/B:SCIE.0000018543.82441.f1) called ideas like this “sleeping beauties”: ignored for years, then suddenly woken up. David Byrne’s new book, [*Sleeping Beauties: Why Good Ideas Go Dormant and How They Wake Up*](https://www.penguinrandomhouse.com/books/734208/sleeping-beauties-by-david-byrne/), takes the idea further. Old ideas like this deserve a second life in the agent era.

## License

[MIT](LICENSE), copyright 2026 Ario Jafarzadeh.
