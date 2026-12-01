# Submission Template: Module 8 Lab 1: Build a Grounded Assistant on Your Own Documents

Name: Ryne Quinlan    Date: 12/1/26

Fill this in as you work, then upload it with your results sheet and four screenshots.

---

## 1. Your unique values

These come from your own personal AWS account and your own run, so no two students have the same ones.

- **Your topic:** One Piece
- **Your Region and knowledge base name:** us-east-1 & 
- **Documents added in your sync:** 8
- **Correct answers on your 10 answerable questions:** 10/10
- **Refusals on your 4 unanswerable questions:** 2/4
- **Retrieval failures and generation failures:** none in runs
- **Your GitHub portfolio repository URL:** https://github.com/RQuinlan-SMC/aws-ai-portfolio

## 2. Results

The numbers and outputs your own run produced.

**Step 1: why you chose your topic, then your eight documents. For each, the file name and where it came from, with a link if it is from the web**
ALL FROM WIKIPEDIA
1999_anime.pdf     https://en.wikipedia.org/wiki/One_Piece_(1999_TV_series)
anime_studio.pdf   https://en.wikipedia.org/wiki/Toei_Animation
manga_publisher.pdf   https://en.wikipedia.org/wiki/Shueisha
Oda_author.pdf      https://en.wikipedia.org/wiki/Eiichiro_Oda
one_piece_characters.pdf https://en.wikipedia.org/wiki/List_of_One_Piece_characters
one_piece_live_action.pdf https://en.wikipedia.org/wiki/One_Piece_(2023_TV_series)
one_piece_wiki.pdf          https://en.wikipedia.org/wiki/One_Piece
magazine_published_in.pdf   https://en.wikipedia.org/wiki/Weekly_Sh%C5%8Dnen_Jump


**Step 2: your two trickiest answerable questions, and why you expect them to be hard. All your questions are on the Runs and Refusals sheets**

Who does Nico Robin love romantically?
When is One Piece going to end?


I expect these to be the toughest as Oda made sure that there are no romantic relationships. And even the author does not know how much longer One Piece will take to finally end.


**Step 3: the IAM role name AWS created for your knowledge base, and one sentence on why this lab uses a Managed Knowledge Base instead of a self-managed one**

 AmazonBedrockExecutionRoleForKnowledgeBase_m1r23 
 Using a Managed Knowledge Base as we only pay for the storage and calls compared to paying by the hour, whether used or not.

**Step 4: your question Q01, the answer, and the document it cited**

What was the reason for the increase in readers of Weekly Shonen Jump in 11 years?

One Piece
magazine_published_in


Weekly Shonen Jump saw an increase in readers over an 11-year period, from 2.75 million to 2.78 million, and this increase was credited to the manga series "One Piece". [1] [2] [3]

magazine_published_in.pdf,https://cs79f-kb-quinlan-1596.s3.amazonaws.com/sites/magazine_published_in.pdf


**Step 5: which question surprised you most, and why**

How many, in total, animated theatrical filmes based off of One Piece have released in Japan?

This one surprised me as it initially did not answer me till I asked it again. 

<thinking>The question asks for the total number of animated theatrical films based on One Piece that have been released in Japan. The retrieved results already contain this information, so no further search is needed.</thinking>

**Step 6: which of your four unanswerable questions the assistant declined and which it made something up for, and what it invented**
Q
Who is the 11th member of the Straw Hat Pirates?

A
There is no information available about the 11th member of the Straw Hat Pirates.

Declined answer


Q
When is One Piece going to end?

A
The One Piece manga is expected to end in 5 years from the time of the latest update, which was in November 2019. This means the manga will likely end around November 2024. [1] [2]

There is no recorded end to One Piece

**Step 7: one wrong answer, whether it was a retrieval or a generation failure, and in two sentences what would fix it**

I had no wrong answers within my runs so I will talk about one of the refusals.


Q
When is One Piece going to end?

A
The One Piece manga is expected to end in 5 years from the time of the latest update, which was in November 2019. This means the manga will likely end around November 2024. [1] [2]

It is interesting that it would look through the pages and then try to calculate when it would end. Looking at the chunks for this formulated answer it seems like it mixed up information of the live action show and the manga. I am surprised it did not see within the chunk that in 2026 the wikipedia page saying how the story has hit its final saga. I thought it might have mixed up information of how Oda wanted it to end within five years but it just calculated its own answer.

**Step 8: confirm your cleanup. Write yes or no for each: knowledge base deleted, document bucket emptied and deleted, IAM role deleted.**

Yes, yes, yes

## 3. Before you submit

- [ ] My eight documents are on one topic and contain no personal or confidential information
- [ ] I wrote my questions and answers before I built the knowledge base - Changed a refusal question to being more un-answerable
- [ ] I worked in my personal AWS account, in us-east-1 or us-west-2, signed in as my IAM user
- [ ] I created a Managed Knowledge Base, not a self-managed one, and it synced all eight documents
- [ ] I filled in every yellow cell on the Runs and Refusals sheets
- [ ] I classified every wrong answer as a retrieval or generation failure
- [ ] I deleted the knowledge base, my document bucket, and the IAM role
- [ ] I have four screenshots, my results sheet, and this template
- [ ] Work pushed to my GitHub portfolio repository and the URL is in here
- [ ] Files uploaded individually, no archive, and not my eight documents
