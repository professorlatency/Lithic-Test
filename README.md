  # Lithic Test – Tristan Hagen

## How I found the hidden challenge

"Cracked the code" seemed like a strange message, so I read through the posting again and noticed the problem solving link. And then clicking the link didn't go anywhere, but it's a super long string so I plugged it into base64decode.org on the hope that it would lead somewhere

## How I decoded the string

I'm still very new to git, because I've been learning it while vibecoding an app. So I used Claude to help me parse out what I needed to do. 

## What the script does

It gives (assuming) a unique code for the project

## The command I ran

DONT_PANIC=1 python3 puzzle.py --candidate "Tristan Hagen"

## The exact output I received
Decrypted password: 42
Candidate: Tristan Hagen
Proof code: d068b6fdc788

## The final decrypted answer

42, which is a HHGttG reference, which I love.

## Tools used

Claude, to walk through the steps for the git repo after discovering the base64 code
Python, to run the script
Github, to post the repo
