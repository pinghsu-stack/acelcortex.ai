---
title: How to Set Up a 24/7 AI Receptionist for Property Management Maintenance Calls (Quo and ElevenLabs)
slug: ai-receptionist-property-management
description: How to set up a 24/7 AI receptionist for maintenance calls in 3 levels, from voicemail to Quo to an ElevenLabs voice agent that knows your tenants.
summary: Move up 3 levels. Level 1 sends after-hours calls to voicemail with transcription. Level 2 uses a phone system with a built-in AI agent, like Quo and its Sona agent, to route callers and take messages. Level 3 is a 24/7 AI receptionist, like an ElevenLabs voice agent on a Twilio number, connected to your tenant records and diagnosis steps, so it knows who is calling, troubleshoots the problem and flags true emergencies right away.
video_id: -Mhm5goWpN0
video_title: I Built an AI That Answers Tenant Calls 24/7 (ElevenLabs + Claude)
video_upload_date: 2026-12-01
cluster: Property Management Operations
status: published
publish_on: 2026-12-01
date: 2026-12-01
updated: 2026-12-01
cta_headline: Want a 24/7 line on your maintenance calls?
cta_text: Acel Cortex is built and run inside our own 800-unit company first. Book a call and I will show you how our AI maintenance line works, with your team approving every step.
---

Last night a call came into our maintenance line about a fridge that had stopped cooling. Nobody on my team picked up. The AI answered, asked for the caller's name and address, and walked through the problem on the call.

That is how our maintenance line runs now at our 800-unit company, and I think it is where the whole industry is heading.

If you are still giving tenants your own cell number, or running everything through text messages, your day is probably reactive to every message that comes in. Something has to change. Here are the 3 levels I would move through, from simplest to what runs on our line today.

## Level 1: Send calls to voicemail and transcribe them

The first step is protecting your focus. At some point you want 3 or 4 hours to do your actual work without interruption, so you start sending calls to voicemail.

Most phone systems can transcribe the messages. When you are ready, you read them, decide which are worth a callback, and do some basic troubleshooting with the tenant.

Most property managers already have this. You are still the one sorting, calling back and diagnosing, so the goal is to move to the next level.

## Level 2: A phone system with built-in AI

Level 2 is a phone system with AI built in that can take messages and handle some of the first conversation for you. The one we use, and one of the easiest to set up, is [Quo](https://www.quo.com), formerly OpenPhone. Its AI agent is called Sona. What I like about it:

- **It is cheap.**
- **It is easy to add people.** You can give each team member a seat and assign phone numbers to them.
- **It has built-in AI and workflows.** You can route each caller differently.

The routing is the big upgrade. A short menu asks who is calling: a tenant, an owner, a vendor or an applicant. Based on the answer, the call goes to an AI agent, gets forwarded to the right person, or goes to a different AI agent with different knowledge.

![A phone system call flow for a property management office: during business hours, callers hear a phone menu where option 1 goes to an AI agent, option 2 forwards to the leasing team and option 3 goes to another AI agent, each with voicemail as a fallback, and after hours every call goes straight to the AI agent](/assets/blog/quo-call-flow-menu.png)

Even the greeting helps. Something like "Thanks for calling [your company]. This line is for property owners. Can I start with your first and last name?" gets the caller to give you what you need before anything else happens. You can also add knowledge and rules for the AI to follow, and turn on caller history so it can see what was discussed the last time that number called.

![The AI agent settings in a phone system with built-in AI: a greeting that tells callers the line is for property owners and asks for their first and last name, shared knowledge, a job that collects owner details, caller history switched on so it remembers previous calls, and voicemail as the fallback](/assets/blog/quo-ai-greeting-settings.png)

If you have nothing set up today, this alone is a huge upgrade.

### Where level 2 runs out

The AI in these phone systems does not know your business. It can take down all the information, but it has no way to check that the tenant calling is actually your tenant, or that the owner is actually your owner. And callers who push hard enough can still get around it to reach the property manager.

## Level 3: A 24/7 AI maintenance line that knows your tenants

Level 3 is a full-time, 24/7 receptionist that runs on your own diagnosis process. This is what we built, and it solves a lot more for my team.

![3 ways in, one place it all lands: tenant requests come in through the tenant portal, by text message for new requests and updates on open jobs, and now by phone call answered by AI day or night, and every one goes to the same AI step that matches the unit, asks a few safe questions and diagnoses the problem](/assets/blog/maintenance-intake-three-ways.png)

Our maintenance line is a Twilio phone number connected to an ElevenLabs voice agent, and the agent connects to our own system, which holds our tenant records and diagnosis steps.

That connection is what makes the difference:

- **It knows who is calling.** It matches the caller's number and address against the tenant records in our property management software, so we know exactly who we are talking to.
- **It follows your diagnosis steps.** You build the process for each situation, and the agent walks the tenant through it. If I can solve a problem without sending anyone out, I would rather do that.
- **It recognizes a true emergency.** You can define what counts: a gas or rotten-egg smell, fire, smoke, or electrical problems a tenant should never touch. For each one, the agent gives very specific instructions on the call, and at the same time our system alerts us.

![The diagnosis guides behind our 24/7 AI line: a guide for each common repair, from a fridge not cooling to a garage door that will not open, plus fixed rules that are always treated as emergencies, like a gas smell, fire, smoke, a carbon monoxide alarm, sewage backing up, no heat in the heating season or a lockout, and jobs the AI never troubleshoots and always sends a person for, like gas appliances, electrical panels and garage door springs](/assets/blog/acel-cortex-diagnosis-guides.png)

If you self-manage your own properties, you already know them inside out. Write down how you handle each situation you have run into, and the agent can walk your tenants through it the same way.

For a closer look at what this sounds like, including a calm caller and an angry one, see [how our AI answers tenant maintenance calls](/blog/ai-maintenance-phone-calls).

## The tools behind each level

| Level | What it does | What we use |
| --- | --- | --- |
| 1 | Voicemail with transcription, you call back | Any business phone system with voicemail transcription |
| 2 | AI answers, routes callers and takes messages | Quo with its Sona AI agent |
| 3 | AI knows your tenants, diagnoses and flags emergencies | A Twilio number, an ElevenLabs voice agent and our own system |

### Quo: the easy upgrade

Quo is a business phone system built for small teams. You set up your lines and team seats, build the call flow with the phone menu, and switch on Sona to answer calls when nobody can. Sona greets the caller, takes down the details and leaves a summary in your inbox. Sona is an add-on to a Quo plan, so check [Quo's current pricing](https://www.quo.com/pricing) before you sign up.

### ElevenLabs: the voice behind our 24/7 line

[ElevenLabs](https://elevenlabs.io) is best known for realistic AI voices, and it also lets you build voice agents that answer phone calls. It connects natively to a Twilio phone number, so calls to that number go straight to your agent. Inside the agent you set the voice and tone, the greeting, the workflow and the instructions it follows, and you can turn on other languages.

ElevenLabs handles the conversation. What makes it a maintenance line is what it connects to: your tenant records and your diagnosis steps. That connection is where most of our build time went, which is why it is a product and not a weekend project.

## Why this matters for property managers

The tenant gets a better experience, because someone picks up at any hour and actually helps. You get your mental space back, because you are no longer on call for every leaky tap. And because the routine calls are handled, you have more time for the relationships that matter, with tenants and with your vendors.

What ties it together for us is the dashboard. Tenant, vendor and owner communication all sit in one place, and the system prompts me when something needs a property manager. That is not something most property management software does on its own.

## FAQ

### Can an AI maintenance line speak other languages?

Yes. You can enable other languages, like Spanish, French or Chinese, so the agent can talk to a tenant in their own language without anyone on your team having to join the call.

### What do you need in place before moving to a level 3 AI line?

Two things. First, written diagnosis steps for the situations you see most, so the agent has something to follow. Second, a deep vendor list. Once AI is handling the calls, you need plenty of vendors and options ready, or every job loops right back to you.

### Is level 2 enough for a small landlord?

For many, yes. A phone system with built-in AI is cheap, quick to set up and already stops calls from interrupting your day. Move to level 3 when you want the line to verify tenants and troubleshoot problems, not just take messages.
