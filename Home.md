# Motivation
Searching Pubmed to learn about a topic in medicine often left me sifting through dozens or hundreds of pages of search results. This project, started in 2017, came from a desire to have a table of contents customized to your individual search. The table of contents was broken out into common questions one would want to answer such as:
* _What interventions have been tried for this condition?_
* _What diagnostic tests are used to evaluate this condition?_
* _What are some causes of this condition?_

Over time, I also included references to clinical calculators on MDCalc that are associated with a search. While, I shut down the public website in 2022, I personally found this resource useful, particularly during the COVID-19 pandemic, when there were interventions I never would have guessed being researched in the literature. For the initial version, the intervention candidates section of the table of contents was generated using a machine learning model I trained (for details see below).

<img width="1056" alt="image" src="https://github.com/nkaramooz/alimbic/assets/6277648/537ebdca-7059-45a0-9852-f3bbc3916108">

# Technical Approach: Abstract Annotation
While there are vector search options that can be leveraged to return better search results, I wanted to try an alternate approach where abstracts were annotated with concepts from a knowledge directly. This rules based approach for annotation worked fairly well since medical abstracts use language that is more predictable than a user a query. In addition, any acronyms used in an abstract are often fully spelled out at some other point in the abstract, which means you can fairly confidently attribute the acronym to the appropriate concept.

The [snomed_annotator.py](https://github.com/nkaramooz/alimbic/blob/master/snomed_annotator/snomed_annotator.py) file has the functions needed to annotate an abstract or query in this way. As an example, the input sentence:

_This is a test article for a hypothetical randomized control trial (RCT) on the impact of sacubitril-valsartan on CHF._

Yields the following output:

`[('this', 0), ('is', 0), ('a', 0), ('test', 0), ('article', 0), ('for', 0), ('a', 0), ('hypothetical', 0), ('randomize', '887729'), ('control', '887729'), ('trial', '887729'), ('RCT', '887729'), ('on', 0), ('the', 0), ('impact', 0), ('of', 0), ('sacubitril', '215856'), ('valsartan', '215856'), ('on', 0), ('CHF', 0)]
`

The first element of the tuple is the original word and the second element refers to the concept ID that the annotator assigned to the token. If no concept was found to match the token, then the dummy value of 0 is used. From this test example, we can see that the acronym _RCT_ was correctly assigned to the same concept ID as _randomized control trial_, but that _CHF_ was not annotated to the concept since in this example, there was no supporting data to infer the appropriate interpretation.

When analyzing the entirety of a pubmed abstract, the data for each abstract extracted in the [pubmed_processor.py](https://github.com/nkaramooz/alimbic/blob/master/pubmed_processor/pubmed_processor.py) is fed to the snomed_annotator, and if _Congestive Heart Failure_ had appeared anywhere in the abstract, then any occurrence of _CHF_ would be attributed to the same concept.

While using this approach is still likely to fail to annotate some concepts in an abstract, it does produce a fairly clean dataset for training purposes.

# Technical Approach: Machine Learning
To build the table of contents, the knowledge graph would allow me to pull out all drugs in the search results of a query, but it would presumptuous to assume that all drugs in the search results are a treatment for the condition searched. In many cases, a drug can cause a condition and it wouldn't be particularly helpful to have these things all mixed. So, it was important to try and build a model that tried to differentiate the relationship between an intervention and a condition in a sentence (I did not get so far as to try to apply this over an entire abstract). 

Since the previous step gave a very clean dataset of concepts at the sentence level for every abstract, it was easy to write rules that said, for example, "All sentences with aspirin co-occurring with heart attack can be interpreted as a treatment relationship." Aspirin isn't known to cause heart attacks so this is a safe rule. Similarly, you can write a rule that says "All sentences where amiodarone co-occurs with cirrhosis can be interpreted as NOT a treatment relationship" since amiodarone isn't used to treat cirrhosis but rather can cause it. 

A few hundred of these rules coupled with a couple million abstracts gave me about 100k sentences total to use across training, validation, and testing. For this dataset, tokens in a sentence were first mapped to their concept if one existed before being converted to an index. So for example, taking the phrase "impact of sacubitril valsartan" would first be converted to "impact of _215856_". These concept sentences were then used to generate the top 50k tokens used for training.

I started the project in 2017 before I learned about transformers, so the machine learning approach I used was to stack LSTM layers. The precision and recall of the model was largely ~80 though I need to dig up the exact numbers. 

# Knowledge Graph
The knowledge graph I started with was SNOMED which can you get in the US through a UMLS license. I like SNOMED because it's a directed acyclic graph that captures a richness that some other ontologies don't. The UMLS ontology would be another option though as a Frankenstein ontology it feels a little less cohesive to me.

Over the years, I've made both manual and programmatic edits/additions to the graph to augment how well the snomed_annotator works. At this point, there's enough well annotated data that it would make sense to move away from the rules based approach and leverage a transformer model to annotate these concepts. 

# Future directions
While the project is largely on pause save for cleaning up the codebase, I do think exploring the interaction of LLMs and knowledge graphs would be useful, particularly as it pertains in the healthcare space. Ensuring that the response from an LLM does not violate the relationships in a vetted knowledge graph could be an approach to addressing hallucination. (I also think this more closely mirrors how humans think and communicate). 
