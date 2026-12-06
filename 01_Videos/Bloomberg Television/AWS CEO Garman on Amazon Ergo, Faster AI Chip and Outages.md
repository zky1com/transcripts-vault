---
title: "AWS CEO Garman on Amazon Ergo, Faster AI Chip and Outages"
people_mentioned: []
channel: "Bloomberg Television"
channel_id: "UCIALMKvObZNtJ6AmdCLP7Lg"
video_id: "LdBL-7-rPIw"
url: "https://www.youtube.com/watch?v=LdBL-7-rPIw"
publish_date: 2026-12-01
publish_timestamp_utc: "2026-12-01T21:17:30Z"
duration: "11:30"
duration_seconds: 690
views_at_import: 31028
transcript_language: "en"
has_captions: null
transcript_status: "done"
word_count: 2442
content_type: ""
delivery_mode: ""
broad_category: ""
subcategories: []
series_name: ""
episode_id: ""
primary_person: ""
host_names: []
interviewer_names: []
interviewee_profiles: []
speaker_profiles: []
organizations_mentioned: []
locations_mentioned: []
tools_mentioned: []
companies_mentioned: []
topics: []
tags: []
---






## Full Transcript

<details>
<summary>Click to expand full transcript (2442 words)</summary>

I'm Tyler Kendall here in Las Vegas. I'm
pleased to say I am joined now by the AWS CEO, Matt Garman. Matt, thank you
so much for joining us here on Bloomberg on a day where you have had a
flurry of announcements, including Amazon announcing a new open weight model, Amazon Ergo. Let's just get
a lay of the land. Who's the customer for this? What's the demand been like? Sure. And thank you for coming
here to reinvent. We appreciate you being here. Yeah. We talk to customers all the time,
and they're very interested in particularly having open weights models. And so Ergo is a new
open weights model. It's actually the most powerful open weight model available for customers for real
workloads today. And part of what customers want is when you go talk to companies, they
like to take their own data and be able to control a model. They like to
post train it and tune it with their own data so that it works great for
their own use case. And there's one thing that customers really love about using open weights
models. And, and they love to have the most powerful models available, particularly from a US
company. And that's what they get with Ergo today, and we're really excited to get it
to customers where they can either customize it themselves or use it in Amazon Bedrock. So you see demand for Open Way, but
you host both closed proprietary models as well. But is this where you see the customer going? We think they're both.
We actually think that there's gonna be a ton of you... Of workloads that want to
use the proprietary frontier models from our partners like Anthropic and OpenAI, and we're really excited
about that. And that business is growing like crazy, and we see more and more customers
who also want to supplement what they do with the frontier models with a powerful open
weights model that is lower cost, a faster performance, and that they have control over. And
so we think Ergo is gonna be a a really nice complement to the other things
that we have available in Bedrock today. So you've also made flurry of other announcements,
including when it comes to a new inference system. That includes a new chip, the Tranium
three SR, focused on decoding. And I wanted to ask why launch this now? Because it's
part of my understanding that you already have a partnership with Cerveris for a similar decoder
chip. Well, we wanted to really... It it turns out that what you need
is you actually need a deep integration in between the various different chips. And so we
actually deeply integrate Tranium three, which is our very powerful AI chip, with this new Tranium
three SR chip. And so they have to be engineered together. And so we originally wanted
to try to think think about if we could do it, you know, piecemeal. And it
turns out they really need to be built together, engineered from the beginning so that they
work very closely together because they're each doing a different part of the inference workload. And
together is where you see this fantastic performance where we're getting over 2,000 a minute, out
of our new ergo models, running in this kind of turbo mode as we called So just for clarity, though, does this have
any impact on... Or implications on your use of service trips? Are you gonna be cutting
back in any way? No. I mean, that that was always kind of
a separate partnership. This is something that we've been working on for a long time in
our own, and and it's something that we we feel really excited about that is how
we think we can best deliver outstanding, really fast performance device wins. Part of the bigger picture when it comes
to the chips that you're developing is that you've said that you'll make them available outside
of AWS. Right? I think the the timeline here is end to end of next year.
Yeah. And I'm wondering if you could just talk a little bit more about how you're
thinking about that, including if you're lining up any neo cloud partners to help you with that. Well, yeah, there's... It's a it's a
great question. When we talk to customers, they wanna be able to run Trainium both inside
of AWS across most of their workloads, but there's some places where they actually wanna run-in
other places. And whether that's, in a sovereign world where they wanna run-in their existing data
centers for... From government workloads or for highly regulated workloads where they have an existing data
center and they wanna run Trainium. And so those are the use cases that we're actually
seeing, that people are really quite interested in doing. And so we think there's a... An
interesting business opportunity and a very exciting one where we can help Trainium run-in other places
outside of AWS even though most... We think the vast majority of use cases will live
inside of AWS. When you're talking to customers, is the conversation
more about cost, or is it about capacity, or or is it about both? About all. It might be
they have an existing data center that they wanna use. Right? They've already spent the money.
They have a data center. They wanna take advantage of it. Sometimes they want control over
the work... Workloads. Maybe it's a a government organization that wants to have tight control over
kind of a a deployment that only lives in in on prem with them. Sometimes it's
just other places where we think it's an interesting business for us where we can actually
go and and sell the chips, and there's there's a huge amount of demand out there.
And so we're we're quite interested in opening that up. It's a it's a very interesting
and large business and and one that we think we can be very successful at. If we stick with chips, you are, of
course, both a customer and a competitor when it comes to NVIDIA. CEO, Jen Crumpton, was
on Capitol Hill today, and I wanted to ask you about the company's fallout, but maybe
through the lens of export controls and whether new export controls on NVIDIA chips will actually
create more supply for you to buy more of NVIDIA's chips if if they're not going
overseas. Well, I I can't comment on how their
allocation of chips goes or other things like that. I think the export controls are great,
and they've been in place for a while. So this is really just enforcing the rules
that have already been there, and they're they're ones that we feel, are are actually good
for the country and and and excellent. One of the things that we think actually helps
customers around the world is that AWS services are a control point that actually the government
can know and approve certain customers to be able to use and have access to inference
engines for customers where the use cases are appropriate and things like that too. And so
we're we're... We've been working closely with the government. We think the the role... The rules
make a lot of sense. And whether it frees up more chips or not, you know,
I think the supply chain is complex and kind of... Is that always the gating constraint
for us? Sometimes it is. Sometimes it isn't. Sometimes it's, you know, data center build out.
Sometimes it's memory and other components like that. So, all of those are are important parts
of that, and, we're excited to keep growing. One very quick follow on this because you
did mention that export controls have been on the books, but we've also seen a push
to tighten them. The commerce department last month Yep. Did issue that interim rule where we
are now seeing US government approval needed when it comes to purchase of chips, in Southeast
Asia. And I'm just wondering if that's impacted any of your forward planning or or your
capacity at all. No. We we have we have a ton
of customers in Southeast Asia. Happy to to meet all the the compliance regimes and and,
rules that the the US government's putting into place. And, but but no major changes for
us. It was, largely kind of how we're already running the business. In the final minutes I have you, I
want to get to security and some of those announcements today. But very quickly, if we
could just go from international to perhaps the domestic climate, you are developing in states that
have elected governors that campaigned against data center development and the AI build out at large.
I'm thinking about states like Texas, Ohio, Georgia, where governor elect say they wanna put some
curves when it comes Yep. To the build out. Are are you planning to change any
of your development plans in response? It it turns out actually if you if
you really sit down and talk with those those governors, which we have, by the way
Oh. But they really... They're not against the the expansion of technology or us for it
to build out. I mean, it's such an important part of our economy. What they don't
like is irresponsible data center build out. And you've seen some of these on the news
where certain data center providers even flaunt the fact that they're not following restrictions because they
think it's cool and they don't have to. That's not how we build data centers. We
really are intentional about thinking about how we work with communities we operate in. We work
with the governments that we work in. And so we've worked with all of those various
governors and are actually working on frameworks that define what is a responsible data center builder.
How do you make sure that you're paying your way, how do you make sure that
you're not impacting rate payer rates, how do you make sure that you're responsible using water,
all of those things, which we already do. And so we actually think this is gonna
be great for what we do because it actually is gonna hold everybody to the appropriate
bars where you can actually be a responsible data center developer. And so we're excited to
work with, those administrations, and and we're already very deep in those discussions with them. With the governor elect. Yep. As a reminder,
we are here on Bloomberg Television and radio sitting down the AWS CEO, Garman. I wanna
get back to some of the announcements that were announced today. A lot of them are
adjacent to security. Right? You had AWS Greenlight automated reasoning service to help prevent rogue agents,
also continuum capabilities that impart guard against attackers. I think it's fair to say that Americans
have been a little bit on edge amid a flurry of Yeah. Technical outages. We don't
know the causes for a lot of them, but I'm wondering how you're thinking about this.
And if you could talk to me about bridging the gap here to help for widespread
agentic AI adoption Yep. When it feels like security is perhaps one of those inhibitors for
it to be. Yeah. We think about it in a couple
ways. Number one is, is you're exactly right, is that number one is companies wanna be
able to trust agents that they go and autonomous agents that they run-in production. And so
green light allows them to set rules that we a 100%, enforce that agents will always
follow. And so agents won't escalate their privileges. They won't share data that they're not supposed
to. And we can have a set of rules that are provably... Can be held at
all times. And this is very... Something different that's never really existed before, and so we're
quite excited about that. On the flip side of it, we also have a security service
called Continuum to help customers with... Against kind of many of these security threats. It turns
out that many of the AI models out there are quite good about finding security vulnerabilities
and, unfortunately, for attacking customers. And so what it means is customers need new tools in
order to protect themselves. And so I actually think one of the largest uses of AI
is going to be for security so that people can find vulnerabilities in their software, can
protect against agents that are trying to attack them. And that's part of what we launched
with Continuum today to help companies secure both their code and all of their enterprises from
from bad guys out there. And you had active feedback from customers that
this was something that would be not just in demand, but could actually fuel fuel growth. Yeah. Absolutely. We've we've actually rolled
this out with customers already, and we have found vulnerabilities in their systems that they quickly
go and actually are able to autonomously patch and fix ahead of anybody taking advantage of
it. So this is this is actually one of the fastest growing services we've seen. We've
already... It's in the last month since we've launched it. We've seen hundreds and hundreds of
our very largest customers flock to the service and start to use it as a way
to protect them from some of these agentic attacks. Going back to just the idea of the
software outages that we have seen, that have impacted governments, banks, airlines. Is there any insight
that you can give us into how we're looking at that and the broader tech ecosystem
amid what is some discomfort among the American public? I I understand why people are trying to,
like, connect dots between all of them. Yeah. Many of them are unrelated. Some of them,
frankly, are because there's a lot of companies that are actually patching their software from vulnerabilities
they're finding. And so as they're patching them, they're moving really fast, and sometimes that is
unfortunately breaking things. Part of what we're trying to do is help them be able to
do that more safely and more securely so that they can do that quickly. Because they're
trying to get ahead of this security risk that's coming, and so that's where some of
these things are coming in. But there's no kind of, like, you know, big conspiracy of
things that are happening, but it is a lot of people working to really secure their
systems quickly.

</details>
