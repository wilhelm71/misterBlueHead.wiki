Mister Blue Head or MBH is a tiny chatbot. 

It was originally meant to be able to answer questions on my CV, and also a little inspired by the program ELIZA.
Now it is called mister blue head. Due to the blue head character images in it. 
(I did not want to publish my CV on github, for all to edit :O)

The project is written in PHP. The dataset is less then 30kb, and coded in json.
MBH works by having a number of questions, described in several ways. And for each question, there are a number of potential answers.

The "magic" is done by measuring how "close" your question is to each question in the system.
Even though it is simple, it can give a "wait a minute" moment, to the chatter, since it reacts to un-precise input, just as you would expect a person to do.
When the question is matched to a question in the dataset, one of the predefined answers (randomly chosen which), is returned.

Closeness or distance between your question, and the question in the question list, will be determined by how many words match from your question, to the question defined.

Examples:
Defined question: How are you?
Possible input query #1: How are you? / Matches 100%
Possible input query #2: How you? / Matches 66%
Possible input query #3: You how? / Matches 33%
Possible input query #4: Hoe are you? / Matches 81%
Possible input query #5: Hoe ar you? / Matches 66%

To add a little more realism, a level of boredom is simulated, when the same question pops up several times in a row.
And to add a little more fun, a picture of me is attached, where you can see my face change to thinking or surprised poses, when questions make sense or not.

Below you can click a link to test it out, without installing it.
[Link](http://dustymurray.com/misterBlueHead/?input=hmmm&session=660521221)

