# Identify Related work
The purpose of this document is to give a quick description of how to find material to review in order to identify related work for a master's thesis at LTU. Across a set of different students, I have noticed that there have been difficulties in understanding a) what related work is, b) what the purpose of related work is, c) how to find candidate works for related work, and d) identifying related work.

Identifying related work is a **very** time-consuming process, and doing it in a methodical manner can be difficult. There are literal papers written on only the methodology of identifying related work. Unfortunately, it is not possible to allot enough time within the master thesis course scope in order to do a proper review; i.e. this document instead aims to show something that is reasonable to achieve within some number of weeks of full time.

Issues that I have seen from master theses over the years include:
1. Related work becoming an afterthought, i.e. we create a solution to a given problem, and then we attempt to locate related work. The consequence of this is that the work is probably not novel, as it does not build on top of existing solutions or does not try to address a challenge that all other solutions have not.
2. Related work only containing examples rather than presenting the state-of-the-art regarding the problem that the student wants to examine.
3. Or most critical, no related work is presented.

I will divide this document into four parts in order to better equip (my) master's thesis students for this purpose, which will, hopefully, result in better works.

## What is Related work?
Related work is one of the chapters that is required to exist inside all master theses that are completed at SRT at LTU, and it should present the reader with the current state-of-the-art, i.e. what other people have done in this domain to address questions similar to the research questions posed in the master thesis. 

You can think of related work as: ["A literature review, research review, or related work section compares, contrasts, synthesises, and provides introspection about the available knowledge for a given topic or field. The two terms are sometimes used interchangeably (as they are here), but while both can refer to a section of a longer work, “literature review” can also describe a stand-alone paper."](https://www.cmu.edu/student-success/other-resources/resource-descriptions/related-work.html).

Often the related work chapter or section will first present a set of relevant papers and, in the end, create some synthesis to prove where the limitations of these works are, i.e. where the student's work moves the collective knowledge regarding some area forward.

## What is the purpose of Related work?
The main purpose of related work is for the thesis to have a base from which to start working in order to solve some problem. For example, say that I want to propose and develop a solution regarding autonomous vehicle control on public roads. Well, the first thing that I have to do is to state what the current solutions are in order to find some way to improve them. This is only achievable by examining and stating the related work (aka state-of-the-art).

## How to find candidate papers for Related work?
This can be the most difficult part as it requires some prerequisites, such as keywords.

### Keywords
Keywords or search terms are words that are highly relevant for the papers that you want to identify. These can either be defined by the author or automatically generated from the text by journals/conferences. Unfortunately, finding good keywords is not really easy and requires quite a lot of background knowledge in the domain. All I can recommend is that, from your initial search when writing the proposal, maybe discuss with the supervisor, trying to find words that are used over and over again and starting there. Once you find one paper you can use that, together with relevant papers that have cited it, to find more keywords.

For example, if we continue with the domain of autonomous vehicle control, we have to be able to see the world. Maybe that will lead us to the keyword **perception**. Furthermore, we obviously also have the keywords **autonomous**, and **vehicles**.

### Search engines
Once some initial set of keywords have been identified, we can now use these to search some database. I often default to [Scopus](https://scopus.com) as it allows for the use of Boolean algebra between search terms, helps us find more keywords, and has many ways to filter the literature data. Other options are [google scholar](https://scholar.google.com) and [web of science](https://www.webofscience.com/wos/woscc/smart-search).

### Example search
So above we have 3 different search terms:
1. perception
2. autonomous
3. vehicles

What if we just put these into Scopus? What will the result be? Well, at the time of writing, I get a result of 13635 documents. These are way too many to review, so we have to decrease the number of results. This can be done by filtering. Start by filtering to somewhat newer works, maybe in the last 5 years. Furthermore, we can go to the keyword filtering to see if we can find any keywords that help us narrow it down. Maybe add "reinforcement learning" to our search, which then brings us down all the way to 483 documents. Continuous filtering is required until we are down to a set that we feel is possible to start sifting through. My aim is typically 100-ish papers. Don't worry, this sounds like a lot, but this is just the initial data. We will sift through them to decrease this amount considerably.

*Note: Another way to decrease the amount of search results is to add "survey" to the search terms; that will give us only survey papers in the domain. These can be very useful if well-written, as they will not only present proposed solutions but also present the current challenges in the domain and present the gaps they see, i.e. what are the next steps to research.* 

## How to sift through and identify relevant Related work?
Assuming that you have a set of around 100 papers from your search, you can now sift through them in order to find the most relevant papers. This is usually done in steps. These steps are used in order to spend your time in the most efficient way such that you do not spend time reading papers that end up in the results of your search but are irrelevant to your research questions. When you are performing these steps be a bit bold in what you remove. If you have any doubts that these are not relevant, just remove them. Do not think that "they might be good if I read the entire manuscript". From my experience that almost never holds true.

The steps I usually take are:
1. Review the title only. If the title is relevant, I will keep it in the potential pool of papers; if not, I will remove it.
2. Review the abstract. If the abstract is relevant, I will keep it in the pool; otherwise, remove it.
3. Skim through the pool of papers. Check the graphs and figures. See if it seems relevant. If not, remove it from the pool.
4. Read the abstract, introduction, and conclusion of the papers left in the pool. If they appear not relevant for the work, remove them from the pool.
5. Lastly, read the entire manuscript. Here you are finalising the pool of papers that are worth citing, discussing, and synthesising in your related work chapter AND will help you start the work that you want to do in the thesis.

*Note: When I say "is relevant" here, I usually have written some inclusion criteria that it has to have reached to be included. These can be "must be written in English", "peer-reviewed manuscripts only", "must have an actual implementation attached to it", "must do control on a real vehicle", and so forth. This has to do with what exactly you are researching and want to achieve.*

Once you have gone through all of these steps, you should be left with a set of relevant papers that can be the starting point. 

## Locating additional literature
In order to minimise the risk that you have missed some very relevant papers, it is often good to perform both a backwards and forward search of the papers that ended up in the final pool. 

A backwards search is basically looking at all papers that the main paper is citing. This can be a great way to locate relevant papers or locate important background information that can be used to argue WHY you are doing the research you are doing (introduction and background chapters). I usually do this manually when I am reading the papers, i.e. I see a sentence that is good with a cite at the end, I mark the cite in the paper I am reading and then look it up later to determine if it is worth my time to read or not.

A forward search is a bit more crucial to do, as that identifies papers that cite the paper that you are currently reading. The easiest way I find to do this is to copy the title directly into Scholar and then press "cited by". That will give a list of papers that have cited the paper that you are reading. I usually follow the exact same steps when I am reviewing this list as I did when I sift through the initial literature pool.

In addition, you can put the titles into [Connected Papers](https://www.connectedpapers.com/) in order to get a graph in order to locate even more papers. However, from my experience, this is a bit hit and miss. Furthermore, you can only do a small number of papers per day without paying.

## Additional information
If you want a more formalised method, there are endless papers that have talked about how to perform a systematic literature review. One example is: [Guidance on Conducting a Systematic Literature Review](https://journals.sagepub.com/doi/10.1177/0739456X17723971), which proposes an 8-step process.

If you feel I have missed something (certainly) and want to contribute, just send a pull request.
