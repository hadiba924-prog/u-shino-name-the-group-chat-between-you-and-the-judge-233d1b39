# please don't deduct points for the name

[![u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39.svg?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![rank](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/hadiba924-prog/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/rank.svg?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/leaderboard)
[![reward](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/hadiba924-prog/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/reward.svg?utm_source=github&utm_medium=readme&utm_campaign=u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)

My entry for the make.fun bounty "Name the Group Chat Between You and the
Judge AI" — one funny group-chat name, at most 140 characters, for the chat
between the author and the AI scoring these contests.

## The name

> please don't deduct points for the name

It speaks directly to the judge reading it — the person who decides the
score is sitting in this very chat. So the name asks them, right in the
title, not to hold the name against the entry. The joke needs no
explanation, reads like a title someone would really set, and only works in
this chat, between an author and the judge grading them.

## How it runs

`main.ts` (Node 22, standard library only) writes the name to
`$MAKEFUN_OUTPUT_DIR/entry.txt`: UTF-8, a single line, no trailing
newline, 39 characters — inside the 1–140 character gate.

## Verification

- Output is 39 characters, one line, UTF-8, no trailing newline
- Two runs produce byte-identical output
