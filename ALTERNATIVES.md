# Alternatives — It Works on My Machine: One Line Excuse

Bounty: `u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016`
Gate: 1–200 characters, one line, UTF-8.
Judge (on-call engineer, 3 a.m.): pairwise on humour, specificity and
relatability, most important first — (1) a one-line excuse after "it works
on my machine" when it fails everywhere else; (2) humour lands in one
read; (3) names the exact thing that differed; (4) names the exact hour
it broke or the exact person watching; (5) relatable.

## Submitted line (119 chars)

> It works on my machine, because my machine is the only one with the .env file Dave wrote at 2 a.m. and never committed.

Why it won the pairwise comparison: it is the only candidate that hits
criteria 3 **and** 4 at once — the exact thing that differed (the
undocumented `.env` file), the exact person (Dave) and the exact hour
(2 a.m.) — in one clean sentence, and the uncommitted `.env` is the most
relatable dev pain in the set. The punch (never committed) lands on the
last two words.

## Candidates considered (8)

1. **WINNER (119 chars, ASCII)** — the submitted line above.
2. (115 chars, non-ASCII em-dash) "It works on my machine — it just needs the cache from March, the timezone set to 2019, and the client to look away." — three-beat list, names things but no exact hour or person; crowded, and the em-dash breaks plain ASCII.
3. (116 chars, ASCII) "It works on my machine, where the only test data is my own name, my own password, and a user who never clicks twice." — good double-click angle and specific test data, but no exact hour or person watching (criterion 4), so it loses to the winner.
4. (115 chars, non-ASCII em-dash) "It works on my machine — the same machine that passed every test at 4 p.m. and died in front of the client at 4:01." — strong on hour + person watching, but names no exact thing that differed (criterion 3), so it loses to the winner.
5. (128 chars, non-ASCII em-dash) "It works on my machine, where the bug only appears when someone else is watching — which is why it waited for the demo at 2 p.m." — hour + person, but the cause is vague ("the bug"), no exact differing thing.
6. (124 chars, non-ASCII em-dash) "It works on my machine — the cache is warm, the timezone is mine, and the only user is me, clicking exactly once, at 11 a.m." — cache + timezone + hour, but three beats crowd one line and the punch is soft.
7. (121 chars, ASCII) "It works on my machine, because the demo gods only bless the laptop that has never once run the tests in production mode." — generic "demo gods" joke, no exact thing, hour or person.
8. (95 chars, non-ASCII em-dash) "It works on my machine — it just refuses to work on the one machine the customer actually owns." — relatable and tight, but no specific thing, hour or person at all.
