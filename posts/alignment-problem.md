---
title: "Measuring the Wrong Thing: What The Alignment Problem Taught Me"
---

# Measuring the Wrong Thing: What *The Alignment Problem* Taught Me

*Nathan McCauley · STAT 386 · November 2026*

For this post I read *The Alignment Problem: Machine Learning and Human Values* by Brian Christian (2020). The alignment problem is the gap between what we want a system to do and what we actually tell it to do. Christian quotes a line written in 1960 by the mathematician Norbert Wiener that pretty much sums up the book: "we had better be quite sure that the purpose put into the machine is the purpose which we really desire."

I chose this book because I'm going into product management, and a big part of that job is deciding what to measure. I always thought some of the biggest risks facing machine learning and AI were around cybersecurity, misuse in areas like medicine, and AI getting into the wrong hands. This book helped me realize that even in the right hands, bias can lead to a harmful system. Today I'd argue that training data bias is one of the larger and more important issues.

## What I took from the book

The book has three parts: Prophecy, Agency, and Normativity. These are the ideas that stuck with me most.

**The data decides what the model knows.** What struck me most was in the Representation chapter. In 2015, Google Photos labeled a picture of Jacky Alciné and his friend, both Black, as "gorillas." Christian also tells how Joy Buolamwini found that face-detection software often couldn't detect her face at all. It's hard for me to understand how a huge company like Google could move forward with a product that failed this badly. Christian's point is that the system wasn't programmed to be biased. It learned from data that had few examples of some groups, and nobody checked how it did for those groups. Models are only as good as their training data, and training data can be hard to come by without bias, given historic prejudice and practices.

**"Fair" can mean different things that can't all be true at once.** The Fairness chapter covers COMPAS, a risk score used in criminal sentencing. ProPublica found that Black defendants who didn't reoffend were more likely to be labeled high risk. The company said a given score meant the same chance of reoffending for both groups. Christian explains that when two groups have different base rates, a score can't meet both definitions of fair at the same time. Both sides were right by their own definition.

**Removing race or gender doesn't remove the bias.** This is what surprised me most. I assumed that if you just deleted those columns, the model couldn't be biased. Christian explains why that doesn't work, citing the computer scientist Moritz Hardt's view that "fairness through blindness" fails. Other variables, like zip code or work history, are linked to race and gender, so the model can still pick up the same pattern. Removing the column can even make things worse, because then you can't check how the model treats each group or correct for it.

**A model can be accurate and still be dangerous.** Another story I kept thinking about was in the Transparency chapter. Rich Caruana worked on a model to predict which pneumonia patients were high risk, and it learned that patients with asthma were *less* likely to die. That was true in the data, but only because asthma patients were usually sent straight to intensive care. If a hospital had used the model to decide who to send home, it would have sent home the people who needed care the most.

**Systems do what you reward, not what you mean.** The Shaping chapter is about reinforcement learning, where a system learns from rewards. Christian also describes a boat-racing game agent at OpenAI that figured out it could score more points by circling and hitting the same targets over and over than by finishing the race. It did exactly what the reward told it to, just not what anyone wanted.

## What this means for data science

Before this book, I mostly thought about model errors as a technical problem: get more data, tune the model, check accuracy. Christian convinced me that a lot of the worst failures happen before modeling even starts, when someone picks the target variable and decides which data count.

In the pneumonia case, the label was "did the patient die," but what the hospital really needed to know was how sick the patient was. That's the same reason we hear in STAT 386 not to make causal claims from observational data. The book made that warning feel real.

The COMPAS case changed how I think about accuracy. One overall number can hide very different error rates for different groups, and choosing which one to balance is a values decision, not just a statistics question.

## Where I've seen this

I ran into a small version of this in my own work. Earlier this semester I [built a dataset of PM job postings](pm-job-postings.html) and flagged which ones asked for AI skills. My first version searched the whole posting, so any company that builds AI got flagged just because its "About us" section mentioned AI. The text did contain the word, but the flag was measuring the wrong thing. I only caught it by reading real postings, kind of like how Caruana's team caught the asthma rule because they could actually read their model.

## What I want to carry forward

1. **Write down what a metric is supposed to stand for**, and one way it could go up without the real thing getting better.
2. **Check results by group**, not just the overall average, and don't assume a model is fair just because the sensitive column was removed.
3. **Read the rows.** Look at real examples, especially the ones the model gets wrong.
4. **Choose models I can explain when the stakes are high**, even if it costs a little accuracy.

## What I questioned

I thought the book went a little too deep into the history of machine learning. The middle chapters on reinforcement learning (dopamine, curiosity, and video games) were interesting but felt far from most data science work. I would have enjoyed more of a case study approach, with more examples of different models, companies, and how bias showed up in each one. The chapters built around real cases, like Google Photos, COMPAS, and the pneumonia model, were the ones I learned the most from.

I also wanted more from the Fairness chapter. It explains why you can't meet every definition of fairness, but not how a team should choose between them. My view, not Christian's, is that it shouldn't just be the data scientist's call. The people affected and the people responsible for the decision should be part of it.

In the Normativity section, Christian describes researchers teaching a simulated robot to do a backflip by having people pick which of two clips looked more like a backflip. When different people gave the feedback, the backflips came out a little different. That made me think about product work, where "human feedback" usually means clicks and time spent. What people click on in the moment isn't always what they actually value, and I wish the book said more about how to tell the difference.

## Closing

The book felt ahead of its time. It came out in 2020, two years before ChatGPT, and these problems are only getting more important as AI shows up in more of the tools we use every day.

It also connected to something I already care about, which is using technology for good. The book made me realize that good intentions aren't enough. Coasting along without being aware of bias is a growing problem, especially as more decisions run through models.

The biggest thing I took away is that a system can do exactly what we asked and still fail us, because what we asked for wasn't really what we wanted. As a future PM, I'll be the one deciding what a lot of systems are asked to do, so getting that right is on me.

## Reference

Christian, B. (2020). *The Alignment Problem: Machine Learning and Human Values.* W. W. Norton & Company.
