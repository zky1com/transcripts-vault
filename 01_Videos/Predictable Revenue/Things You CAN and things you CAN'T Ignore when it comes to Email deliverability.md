---
title: "Things You CAN and things you CAN'T Ignore when it comes to Email deliverability"
people_mentioned: []
channel: "Predictable Revenue"
channel_id: "UCaQX8Um5FmYKfDFZO8a9vyw"
video_id: "BTg0Yzpw_iM"
url: "https://www.youtube.com/watch?v=BTg0Yzpw_iM"
publish_date: 2023-07-14
publish_timestamp_utc: "2023-07-14T12:30:05Z"
duration: "5:29"
duration_seconds: 329
views_at_import: 23
transcript_language: "asr-en"
has_captions: null
transcript_status: "done"
word_count: 1015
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
<summary>Click to expand full transcript (1015 words)</summary>

[Music] are there any new records any new DNS things that are like um I like I know dmarc quarantine um a policy is now a big one when dmarc first came out they said hey just publish anything P equals none means nothing happens it just means hey I put up a demarc record to show you that I'm watching now the new thing is you need to have quarantine dmarcp equals quarantine um if you do uh every time I do an MX toolbox test and I'll I'll throw a link to like the email health check down below so you can kind of see what I'm talking about there it seems like there's new um there are new errors and new warnings maybe not errors but new warnings that pop out pop up like reverse DNS does not match SMTP Banner um SOA refresh value outside a recommended range so a serial number format invalid what are these things are they relevant should I ignore them is did my marketing team cause that yeah most of that stuff you can't ignore um for the for the purposes of this though the ones that the big ones that are coming like there's something called bitty right like that's like the the image that you have to basically certify on your local machine and then you have to you know it's like if you want to go do that box or something yeah and then you can go do that now you don't really need to I have we started like I haven't tested it uh much but so I'll be careful I haven't tested somebody can say well you're an idiot like I haven't tested it so it could help but I also think like the if you have the same bimy like on all of your domains like I don't see that working you there'd be quite an effort there and it just isn't something that I thought I could get the return out of otherwise I probably would have already built that automation for it but um you know I don't you know the other ones I haven't seen I mean the biggest thing is like the alignment stuff is starting to become a problem or if you're another one that I'm noticing is like if you're managing a lot of domains it's easy to screw one of them up so what I would say is rather than going into like any of this new stuff like I would start to look at just hey do I have D Kim D mark SPF on because it's I have 10 or 15 domains right now I'm actually scanning pretty much all the domains in SAS right now any company that's a SAS company and I'm I could see every domain that has a issue right now right sort of a interesting play there but you know it's I'm hoping to clean up uh DNS records build a sort of like a tracking and then start emailing the it teams just letting them know that the right the records are off just to try to help out every company you know as like our you know I won't it's one of the things we're looking to do so anyways but that's what I would say is check all your records right like that's easy and check them frequently because you could actually screw them up pretty easily if you do anything to those domains um traveling to Jesse's point I wouldn't worry too much about those so uh dmaccam and SPF are the main ones for deliverability so is actually more um from my understanding and Remembrance more severe configuration issue um I believe it means state of start of authority um I believe I might be miscorted right um that might start of authority is basically defining the principle that um the email is not originating from the right server on your right DNS engine which means you need to look into confirming your MX records have been correct so while dmac D came in the SPF are more deliverability and Security based protocols um uh the the SOA error that you said or whether there's a bunch of you know you reverse proxy your reverse DNS is not set up that is actual your setup is wrong by itself fundamentally so you need to fix that so um some of them you can ignore because it's just an email provider throwing a fit because it's a new system or new host provider Like Jesse said and some of them if your emails are actually getting delivered right then ignore it if they're not getting delivered then obviously fix whatever is to fix but otherwise I would just not be too fast about like I want to add on to the previous Point um I think you had Eric um from say a few weeks ago and then and I like what Eric says then just said it I was like email can because it's so so much to do nowadays it can get uh into an analysis Paradise a parallel system where people are I was like I'm waiting for the moon to be seven degrees from the Sun and then I know the temperature needs to be 42 degrees and that's only when I'll click Send I was like just send only click right left hand yeah and only with my left hand to make sure I'm like balanced on my right foot so you just send right um none of what we're all saying none of all what we're saying is is actually matters if you have a completely separate audience that we've never interacted with right just send test it out the best part of email is it's free unlike Facebook ads where people say test out your ads you're actually burning money with with this yes you're burning leads but there's an infinite number of those so just test and everything else will be fine foreign [Music]

</details>
