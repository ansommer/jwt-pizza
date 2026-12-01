# Curiosity Report: Requirements Elicitation

## Why was I curious about Requirements Elicitation
Back when we were talking about QA, I was curious about how you could actually know how 'quality' should be defined. How do you actually know what users need? I've had many times where I've thought 'ugh I wish they would ask me how to improve this because this feature bugs me every time and it would be so easy to fix!' I also care about this a lot because I have a lot of people in my life whose needs are frequently overlooked or misunderstood. My sister-in-law is deaf, I have ADHD, my best fiend has Celiac. I know how difficult it is to live in systems that aren't designed for you. So how do we know what users need, and how do we account for the diverse needs of users.

## How I researched
I started my just googling how to identify the needs of users, which is how I ran into the term 'requirements elicitation.' Requirements elicitation (RE) is actually a broader category than just 'what are users needs?' It actually is the process of determining all requirements for a project, keeping in mind things such as time/money constraints, or conditions/rules the company has. However, user needs should be a large part of it, since users are generally essential to the success of a product.
Then, I also researched with the HBLL databases to look at some things that are coming out right now as far as RE.
I also talked to my coworkers to ask them if they knew what we do at BYUB to know what users need. We do QA testing and keep track of some analytics, which I already knew, we have also recently started AB testing. My coworkers said that they have done questionnaires before. But overall it kind of seems like we just guess based on what we think.

## What I found
### Requirements Elicitation Methods
There are many RE techniques, but these are some of the more common ones I found. For more in depth information check out these resources. [University of Notre Dame](https://sites.nd.edu/businessanalysis/?page_id=321) [16 Good Practices for RE](https://medium.com/analysts-corner/16-good-practices-for-requirements-elicitation-9a805c663c84?sk=b60b4305d4f04fc38061c2584d6e0aa8)
- **Surveys/Questionnaires**: This is a very common technique since it's fairly easy for both the developers and the users. It is a list of qualitative or quantitative questions for the user to evaluate the product.
- **Analytics/Observation**: This can be you directly observing someone using the website, or there are even tools like [this one](https://dl.acm.org/doi/10.1145/3318236.3318251) that record users' interactions and predicts needs based on their clicks or with eye tracking.
- **Interviews**: This is an in person, usually one-on-one meeting to talk about specific requirements. This is a good way to get in-depth answers but you would need to interview lots of people to get enough perspectives.
- **Focus Groups**: This is where you can create groups of specific users to have a discussion about the needs. It can be very useful but is more time consuming for everyone.

### Difficulties with Requirements Elicitation
RE to me seems like something that is very useful in theory, but probably not implemented as often as it should be because it's not very practical (and according to this [reddit post](https://www.reddit.com/r/AskEngineers/comments/s7u2y2/how_do_engineers_actually_use_requirements/), I would be correct). It can be difficult to get users to provide feedback, and even when they do, it may not be that useful of feedback. Sometimes users themselves don't even know what they want/need, or how to describe it. It can also take a lot of time or effort to gather requirements, and usually, the more accurate of requirements you want, the more difficult it will be to get. That being said, even just using your own experience or brainstorming with your coworkers can be valid RE techniques. Personally, I think the important part is that you at least stop and think about what your users might need. And actually asking them (directly or not) certainly helps answer that question.

Side note: One cool thing I ran into for solving the difficulty of user participation in RE is gamification. Aka, make the RE process like a game for the user. Read more [here](https://research.ebsco.com/c/w2m2q6/search/details/ps2drplxdn?ctx=o_EKscFp9fTxo6u8oB3v8&db=cph%2Ciih&limiters=RV%3AY&pos=4&q=requirements+elicitation&searchMode=boolean)

## My experiment 
I decided to try out some of these methods for a project I am doing at work. It is a website to help our team identify and fix problems when we send content items(movies, shows, episodes, etc) to our partners. My method included observation and a questionnaire
![Feed Website](curiosity_image.png)

### Experiment process
1. I explained the purpose of the website (similar to the explanation above)
2. I let the user click around on the website, observing what they found easily, what confused them, or what they didn't notice. I allowed them to ask questions, but mainly asked them to just try to see if they could figure things out themselves.
3. I asked them to fill out this [questionnare](https://docs.google.com/forms/d/e/1FAIpQLSfQbTdpbqWh5ohGFAvHZbcjQHLqcvyUZzS4AZ6vP_mvX_kv8A/viewform?usp=dialog)
4. I analyzed both my observations and their responses

### What I found
It was easy to see why RE can be difficult. I think observing was much more helpful than the questionnaire. None of the people I observed put that there was anything confusing or that they thought could be improved, despite the fact that I watched them be confused, use things wrong, and say out loud to me things they wished would be different. This could be because people don't usually want to put in-depth explanations into their responses, or be because they didn't want to hurt my feelings, or because they really didn't know/realize. 

A few of my observations: 
- They did not realize you could search content by id (although I hadn't realized you could search content by name, since I hadn't built that feature)
- It took more effort than necessary for them to deselect each feed to see results for only one
- It was unclear what 'included' 'dropped' and 'excluded' meant

Overall, I think requirements elicitation is important, even if it is difficult to implement in a useful way. It was really cool to see some of the innovative techniques people are making to improve this, especially with LLMs and AI (although that makes me concerned about privacy, but that's a rabbit hole for another day).
