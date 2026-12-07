---
layout: post
title: "The automation dilemma: Is AI going to hack us all?"
author: tobias_wicke
tags: [blue team, SOC, Security Engineering, AI, ARTEX]
---

Yes yes, I know. ARTEX is the hot shit right now and everybody has something to say about it. Get in line. 

But in all seriousness, what's been happening lately should at least provoke some thoughts. There are dozens of companies that get hacked and there seemingly is no cure for it in sight. But is that really the case? Or are we just living through the next cycle of the erverlasting cat and mouse game between attackers and defenders?

## Why is ARTEX so much better than the rest?

There are tousands of blogs explaining in detail what ARTEX is and why that's bad. So I am not going to repeat that. To just sumarize it: you tell it to hack something and tries its bloody best to do it. As [proven by CrowdStrike reports](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/), this appears to more or less successfull.

So far so good, but what's actually quite interesting is _how_ ARTEX works. Because there's quite a bit more happening than prompting "Computer, hack Korean banks. Make no mistakes". And no, Claude Code or Codex are not capable of doing the same.

ARTEX maps the attacked target internally in a graph of intents and the discovered results of these intents. Let me give you an example: you tell it to attack `example.com`. This goes to a planning LLM (or the so-called orchestrator). This orchestrator creates intents and stores them in the graph (e.g. find out what technologies are used, check for known vulnerabilities or check this specific endpoint for SQL-injection). Each intent is picked up by a separate worker that tries to solve the intent (e.g. exploiting the SQL-Injection in the endpoint). Each worker writes its results back into the graph, either a finding ("The endpoint is vulnerable to SQLi") or a fact ("the endpoint is not vulnerable to SQLi"). On top, a worker can give hints: e.g. "I found credentials in a S3 bucket and hints to a login endpoint. The credentials should be tried on this endpoint." Every time something is written to the graph, the orchestrator is invoked again to create a plan on the newly identified information. With this, the loop continues.

This is exactly the way a human would tackle this problem (at least that's how I do my pentests):

- Create a hypothesis
- Gather information
- proove or disproove the hypothises
- Form a new hypothises on the newly found information

But here's the kicker: this is all happening in machine, not human speed. Remember the workers from above? By default, three of them are running in parallel. I can only speak for myself, but I am not capable of testing three things at once and forming a new hypothesis at the same time.

And this is a real problem: the threat doesn't come from a magic LLM that has super intelligence and knows how to hack anything in the world. The threat comes from rather simple, deterministic code that breaks a big problem into a lot of small problems _with the help of an LLM_. And it is faster than any human could ever wish to be.

### AI doesn't reinvent the wheel, it just spins it really fast

Want another kicker? These frameworks don't do anything new. They simply perform the steps attackers have been performing for the last 30 years. 

OK yes, AI can be used to find new vulnerbilities. And they are a really useful tool to do this. But, at least for now, these automatic frameworks are not doing that. They are simply chaining small steps in a semi-intelligent way. I like to compare it to a breadth-search in a graph instead of a depth-search. The AI has the broad knowledge, the human still has the depth required for the real complex stuff.

So AI isn't suddenly coming up with completely unseen types of attacks. It "merely" (merely with big hyphens, I'll come to that later) commodizes and automates the steps required to succesfully attack someone. Where have I seen this pattern before?

## The everlasting Cat & Mouse game



- explaining artex
  - attack graph, worker etc
  - tedious, hand work gets now automated
- parallel to PS empire/CS/metasploit -> cat and mouse game
- the comparison breaks because the mindset must shift
- automate or get pwned
- ransomware was "solved" because two existing things got better: backups & AV. at the moment, there is no secure by default, zero trust, etc. it's going to take a fucking long time until things improve

# Artex isn't just a hot shit, it's THE hottest shit right now
You want to know what's the thing abput Artex. I can tell you. Fasten your seatbelt: Artex is a pentastin g harness, that's used for overall hacking lately. 

