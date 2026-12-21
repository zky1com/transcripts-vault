---
title: "Things that could kill Email Deliverability"
people_mentioned: []
channel: "Predictable Revenue"
channel_id: "UCaQX8Um5FmYKfDFZO8a9vyw"
video_id: "L-DU_934LTg"
url: "https://www.youtube.com/watch?v=L-DU_934LTg"
publish_date: 2023-07-13
publish_timestamp_utc: "2023-07-13T15:45:01Z"
duration: "8:53"
duration_seconds: 533
views_at_import: 10
transcript_language: "asr-en"
has_captions: null
transcript_status: "done"
word_count: 1614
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
<summary>Click to expand full transcript (1614 words)</summary>

[Music] so let's talk about um I want to spend a few minutes on table stakes and then I want to get into like what can kill deliverability what's changed in the last few years and and then we'll get into we'll land the episode with like the recommended email deliverability stack so let's talk about table Stakes um I suspect most people are going to know about the basic DNS settings SPF dkm dmarc if you don't just do a Google search for SPF and Google or Office 365 and like Google has amazing documentation Beyond those are there anything else that's super critical yeah definitely uh really what you need to think about is and you're talking for delivery setup or whatever like sort of settings yeah yeah so really what you have to do is you have to have those on the other thing is you have to have them really a lot they have to be a line there's another problem that happens where most companies have actually um what they've done is they've installed too many or so many marketing automation systems inadvertently which which is good right like your job board tool your like all these different tools and what happens is sometimes there's a collision between the alignment so like I've seen a lot of companies that have actually screwed this up where if you you know the alignment part is part of it as well so a lot of times people go a lot of people use MX toolbox which is one of the ones to check but you'll go on and you'll say oh wow it's unaligned and what that usually means is when you go back to the return path when you go back to the return when it checks it it basically sees that hey it's not a line because you've you've possibly overwrote or like on the other side it's not the right this happens a lot with like user marketer you might use HubSpot and sales Loft and you have a collision there right there's a little bit of a like half of it will check out it's like it's not going to get you always put in spam but there's just a lot of challenges there so that's where it really makes sense to have your it and team involved the other stuff you really got to watch out for is the volume stuff right sales emails are a unique type they're the only ones that actually get like real complaints right and you should expect it and that's the other thing I don't think people do right because people are now more Savvy to report as spam and this is why I mean I know there's even tools out there that just respond for you but that's the worst thing you could do is help people spam more you don't want to cure spam with more spam right there's there's different things that like take a donation or whatever I'm not really sure what they do but um but what you need to do is not respond and report it as spam if you don't want it in your inbox right that gives the signals back to Google and anybody else who runs mail that way you can prevent spam right that's stuff's not good either so I guess the point is is that you need to keep that reputation and the volumes really matter so if you're sending a thousand out of a domain at once and you're getting X percentage of those are complaints that looks really weird because all the other emails that come out of your company aren't complaints right your marketing team's not getting complain so thus they're doing something completely wrong which is violating to their contract their marketing automation vendor or your HR or your corporate or whatever it is in there no one else is getting complaints except for your sales team so sales email is required you to be essentially on another domain name if you're going to really use them effectively or you're going to only be able to send maybe 50 to 100 a day on that domain because the second that engagement gets screwed up and you hire that six SDR to start sandblasting that's when you're in some real trouble because now your CEO is not going to be able to email investors your CEO is not going to be on the email all kinds of people and that's what usually when I get the call because they search the internet for anybody who knows anything about this and magnet out of 10 times right across to me you know so that I'm getting these like weird like hey it's the VC of you know whatever and that's by the way that's how I can generate a lot of my leads but you know in a lot of ways that uh that's usually what happens is that is the actual problem and and you start to tip now your whole companies in spam your blacklisted at every Fortune 500 account and Microsoft Office won't let a single email through from you or you're sending with another provider or office to Google so those are some of the things that really happen is right now so you just really have to send high quality emails and you have to send a low volume of them across your your infrastructure yeah other table Stakes um so if if the question is determinant um please let me know if I understood it right right is there a question trying to understand uh Beyond spfdkmd Mark is there anything else for us to be um focused on in terms of delibility boosting yeah exactly okay cool um yes so uh all of it will be added on top of what Jesse has said because um he Jesse knows a lot of a lot of things so to jump onto his premise is it's just the dkmd mark SPF as base standards are required but these platforms have will be on that as a way to measure anything um deliverability wise sending patterns matters um sending velocity and frequency matters um the the patterns when I say it is um if you're using sending platforms you should ensure the platform that you're using is not doing 12 12 or 5 12 10 12 15. there needs to be some variance just natural variance right which does mean you don't end up sending 50 emails every single day some days you send 48 some days you send 52 but that is just a natural path of you know delivery the second thing is hooking up your email copy to uh have more variation and that this doesn't mean using variables such as first name personas first and Etc um I believe the stat that I read somewhere was uh it was from one of the Gmail guys on Twitter and they said 92 similarity in cold emails is in in emails is considered um mass mailing so if your email your emails need to be at least you know 92 different from someone else which means the user's pin tax is going to be pretty pretty important spindex is just a way of coming up with variant copy that is synonymous like pie hello hey there instead of just hi um what that does is it assists Google especially since they've moved to more semantic based approach so that's why you will see the classification model is become smarter it uses keywords and phrases now to move emails left right in promotion box Spam box or primary inbox so the more you variate your copy the better it is because when one email within a certain time Gap that's sent gets marked as spam all other email that is also sent within that same time Gap will also get marked as spam even if it originally landed in the primary inbox and that's where this starts getting really really murky and not only that but then you start looking at patterns where you combine that with your signature so if you have the same signature across multiple emails that are being sent out and then it it Associates that variant of copy with this particular signature that permutative combination that then ends up causing all right everything because if you Google Drives some part of their deliverability engine from their SEO engine which is a very intelligent engine and one of their pushes in the SEO engine is that heat experience expertise Authority trust and um experience right and expertise is actually a big factor what we've realized side note but whoever cares about marketing is if you are associated as an expert on Google in a certain topic just saying that you are the author or you edited that particular blog automatically improves the chance of that article ranking higher um this is obviously hypothesis and and subjective but it's just from our experience we've seen whenever we put my name or one of my other team members name who's known in the market for B2B sales just naturally there's a higher chance of it going up versus when we just have our uh you know our content team who also are good at what they do just write that so same sort of experience so if you put signatures that are associated positively great if it's Associated negatively you know uh Billy Farland from fire Festival not going to work out too well right so um just that foreign [Music]

</details>
