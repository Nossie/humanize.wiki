# Rules

These are the rules of `/humanize-en`, each with an example. The numbers are fixed. A new rule gets the next free number, even when it sits in an earlier group. That is why rule 28 sits between 9 and 10.

[Nederlands](Regels) · [Deutsch](Regeln)

## How the command works

The command reads the whole text first. Then it rewrites only what sounds generated. Sentences that already work stay as they are. It adds no content and doesn't explain its changes.

## Two kinds of text

A message, a post or a README intro can have a voice. An opinion helps there, and so do a varied rhythm and "I" where it fits. Sterile text stands out just as much as text full of AI words.

Technical text gets simplified language, based on ASD-STE100 (Simplified Technical English). That covers instructions, error messages, commit messages and reference docs. Use one idea per sentence, active voice and one term per concept. Write an instruction as a command: "Run the migration", not "The migration should be run". Pick British or American spelling and stick with it.

When in doubt, the technical rules win.

## Typical English tells

Generated English has a few habits of its own:

- openers like "In today's fast-paced world", "Let's dive in" and "When it comes to";
- "Moreover", "Furthermore" and "That said" at the start of every other sentence;
- buzzwords like robust, streamline, empower, unlock and cutting-edge;
- "It's not about X, it's about Y";
- questions it answers itself, like "The result? A faster build.";
- "perform an analysis of" where "analyse" works.

> Before: In today's fast-paced world, when it comes to deployments, it's not about speed. It's about confidence. The result? A robust pipeline that empowers teams.
>
> After: The pipeline runs the tests before every deploy. If one fails, nothing goes out.

## Content

### 1. Inflated importance

Words like "pivotal moment" and "testament to" make an ordinary event bigger than it is. Say what happened.

> Before: This release marks a pivotal moment in the platform's evolution.
>
> After: With this release the platform runs on Kubernetes 1.35.

### 2. Superficial -ing phrases

A trailing clause that "highlights" or "ensures" something rarely adds anything. Delete it or name a real source.

> Before: The team expanded the test suite, highlighting its commitment to quality.
>
> After: The team added forty tests.

### 3. Vague attributions

"Experts say" without a name is not a source. Name who says it, or delete it.

> Before: Experts agree that this approach is more secure.
>
> After: NIST recommends this approach in SP 800-52.

### 4. Promotional language

"Groundbreaking" and "best-in-class" belong in a brochure. Describe it plainly.

> Before: A groundbreaking solution that takes your workflow to the next level.
>
> After: A script that deploys in one step.

### 5. AI vocabulary

Some words show up far more often in generated text than in normal writing: delve, crucial, seamless, intricate, tapestry, underscore. Use the plain word.

> Before: Let's delve into the intricate interplay between caching and latency.
>
> After: Here is how the cache affects response times.

### 6. Fancy ways to say "is"

"Serves as", "stands as" and "boasts" usually mean "is" or "has".

> Before: The gateway serves as the central entry point and boasts comprehensive logging.
>
> After: The gateway is the only entry point and logs every request.

### 7. "Not just X, but Y"

The construction pretends X was obvious. State the point.

> Before: It's not just a backup, but a safety net for the whole team.
>
> After: With the backup you can restore a deleted repo within an hour.

### 8. Rule of three

Generated text almost always lists three things. Use the number there really is.

> Before: It delivers speed, reliability and flexibility.
>
> After: The build now takes four minutes instead of twelve.

### 9. Synonym cycling

School taught you to vary your words. In technical text it makes the reader think you mean different things. Pick one word and keep it.

> Before: Start the runner. Then check that the agent is up. If the worker doesn't respond, restart the executor.
>
> After: Start the runner. Then check that the runner is up. If the runner doesn't respond, restart it.

### 28. False ranges

"From X to Y" suggests a scale. If X and Y aren't on one, just list the topics.

> Before: The course covers everything from networking to governance.
>
> After: The course covers networking, access control and cost.

## Style

### 10. Em dashes

This is the clearest tell of generated text. Don't use them. No en dashes, parentheses or hyphens as a stand-in either. A period or a comma always works.

> Before: The migration — which took three weeks — is done.
>
> After: The migration is done. It took three weeks.

### 11. Colon in the middle of a sentence

A colon before a list or an example is fine. As a connector in the middle of a sentence it isn't.

> Before: The result is clear: the build is twice as fast.
>
> After: The build is twice as fast.

### 12. Too much bold

When everything is bold, nothing stands out. Don't bold every name or acronym.

> Before: Install **Terraform** and the **Azure CLI**, then sign in to **Azure**.
>
> After: Install Terraform and the Azure CLI, then sign in to Azure.

### 13. Inline-header lists

A bold label with a colon that repeats the line becomes prose. A bold lead-in that ends in a period and is followed by new detail is fine.

> Before: **Performance:** Performance has improved.
>
> After: A page now loads in 200 ms.

### 14. Title Case headings

Use sentence case. Only the first word and names get a capital.

> Before: ## Installing And Configuring The Runner
>
> After: ## Install the runner

### 15. Decorative emoji

Emoji in headings and bullets say nothing. Remove them.

> Before: ## 🚀 Getting started
>
> After: ## Getting started

### 16. Curly quotes

Use straight quotes. Curly ones also break code that someone copies.

> Before: Set `name` to “prod”.
>
> After: Set `name` to "prod".

## Chatbot leftovers

### 17. Chatbot phrases

"I hope this helps!" and "Let me know if you have any questions" belong in a chat window. Remove them.

> Before: Here's the updated config. I hope this helps!
>
> After: Here's the updated config.

### 18. Sycophancy

Don't open by praising the question. Answer it.

> Before: Great question! You're absolutely right that this is confusing.
>
> After: The port is closed in the security group.

## Filler

### 19. Filler phrases

"It is important to note that" can always go. "Due to the fact that" means "because".

> Before: It is important to note that the job fails due to the fact that the token has expired.
>
> After: The job fails because the token has expired.

### 20. Excessive hedging

One hedge is fine. Four in a row isn't.

> Before: This could potentially possibly lead to some delays.
>
> After: This may cause delays.

### 21. Generic conclusions

"The future looks bright" fits under any piece. End with a plan or a fact, or just stop.

> Before: With this step, we are ready for whatever comes next.
>
> After: In March we move to the new cluster.

## Jargon

### 22. Abstract metaphor nouns

Words like substrate, flywheel, paradigm and north star sound deep and say little. Pick the concrete word.

> Before: This module is the substrate of our platform paradigm.
>
> After: Every other module uses this one for networking.

## Plain speech

### 23. Say what it does, not how it feels

Could the sentence appear unchanged in another project's docs? Then it says nothing about this one. Name the mechanism or a number.

> Before: This keeps your database close at hand.
>
> After: Renaming a column without a migration fails the build.

### 24. Dense sentences

If the reader has to go back to parse a sentence, split it.

> Before: When you set the variable, which lives in the pipeline that belongs to the environment you deploy to, you have to restart the run.
>
> After: Set the variable in the pipeline of the environment. Then restart the run.

### 25. Active voice

Look for "is", "are", "was" or "were" plus a past participle, and name the actor. Passive is fine when the actor doesn't matter.

> Before: The certificates are renewed every night.
>
> After: cert-manager renews the certificates every night.

### 26. Adverbs

An adverb propping up a weak verb often means the verb is wrong. Or that a number is missing.

> Before: The new version is significantly faster.
>
> After: The new version starts in 3 seconds instead of 11.

### 27. The plain word

"Utilize", "facilitate" and "in the event that" are stiff. "Use", "help" and "if" say the same.

> Before: Utilize this script to facilitate environment setup in the event that you need a fresh one.
>
> After: Use this script if you need a fresh environment.

### 29. Mannered prose

A metaphor, an aphorism or code acting like a person, where a literal phrase exists. Say what you mean.

> Before: The state file holds the truth and the pipeline rides along on it.
>
> After: The pipeline reads the state file to see what already exists.

### 30. Over-compression

Arrows, verbless fragments and dropped articles look efficient, but the reader has to decode them. Write whole sentences. An arrow in a table of replacements is fine.

> Before: Token expired → job fails, no retry.
>
> After: If the token has expired, the job fails. It doesn't retry.
