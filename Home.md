# Motivation
Searching Pubmed to learn about a topic in medicine often left me sifting through dozens or hundreds of pages of search results. This project, started in 2017, came from a desire to have a table of contents customized to your individual search. The table of contents was broken out into common questions one would want to answer such as:
* _What interventions have been tried for this condition?_
* _What diagnostic tests are used to evaluate this condition?_
* _What are some causes of this condition?_

Over time, I also included references to clinical calculators on MDCalc that are associated with a search. While, I shut down the public website in 2022, I personally found this resource useful, particularly during the COVID-19 pandemic, when there were interventions I never would have guessed being researched in the literature. For the initial version, the intervention candidates section of the table of contents was generated using a machine learning model I trained (for details see below).

![image](https://github.com/nkaramooz/alimbic/assets/6277648/78f5f3a6-2f46-4c7a-bb65-dff91d64556a)

# Technical Approach: Abstract Annotation
While there are vector search options that can be leveraged to return better search results, I wanted to try an alternate approach where abstracts were annotated with concepts from a knowledge directly. This rules based approach for annotation worked fairly well since medical abstracts use language that is more predictable than a user a query. In addition, any acronyms used in an abstract are often fully spelled out at some other point in the abstract, which means you can fairly confidently attribute the acronym to the appropriate concept.

The snomed_annotator.py file has the functions needed to annotate an abstract or query in this way. As an example, the input sentence:

_This is a test article for a hypothetical randomized control trial (RCT) on the impact of sacubitril-valsartan on CHF._

Yields the following output:

`[('this', 0), ('is', 0), ('a', 0), ('test', 0), ('article', 0), ('for', 0), ('a', 0), ('hypothetical', 0), ('randomize', '887729'), ('control', '887729'), ('trial', '887729'), ('RCT', '887729'), ('on', 0), ('the', 0), ('impact', 0), ('of', 0), ('sacubitril', '215856'), ('valsartan', '215856'), ('on', 0), ('CHF', 0)]
`

The first element of the tuple is the original word and the second element refers to the concept ID that the annotator assigned to the token. If no concept was found to match the token, then the dummy value of 0 is used. From this test example, we can see that the acronym _RCT_ was correctly assigned to the same concept ID as _randomized control trial_, but that _CHF_ was not annotated to the concept since in this example, there was no supporting data to infer the appropriate interpretation.

When analyzing the entirety of a pubmed abstract, the data for each abstract extracted in the pubmed_processor.py is fed to the snomed_annotator, and if _Congestive Heart Failure_ had appeared anywhere in the abstract, then any occurrence of _CHF_ would be attributed to the same concept.

# Technical Approach: Machine Learning


# Knowledge Graph
***
