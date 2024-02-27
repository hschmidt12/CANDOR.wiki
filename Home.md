# CANDOR Meeting Notes

## 2/23/24
**Meeting goals:** Check in about alternative UI and discuss next steps.

### UI design slides:
* [Slides](https://docs.google.com/presentation/d/1FjdT0PO8klV61DFPJojrfmGH6Ah9BxnhsHQNXXbhKa8/edit#slide=id.p)

### Discussion: 
* Moving over to a jsPsych-coded design to allow for more control in how we load conversations and save participant data
* Include some instructions & practice example for what makes something a transition vs. not a transition
* Looking to get turn-level topic boundaries, not word level
* In the output data, we'd love to get the participant ID, trial number, conversation snipped ID (from CANDOR data), topic number and topic label, depending on what participant indicated
* Goal is to align participant data with existing CANDOR data for analysis
* Use up/down arrow to allow participants to move forward and backward in the conversation (scrolling, different pages, etc.)
* When a turn is selected as a topic change, it would be great if it could "glow" and trigger text boxes for participant to indicate the topic before the change and after the change
* Topic before change can serve as a good attention check to make sure topic labels are consistent across sections that participants determine in the conversation
* In the data, we want to be consistent with how we group together the selected "change" turn; click the turn where a new topic starts and include it in the new topic when grouping later on

## 12/12/23
**Meeting goals:** Check in about Qualtrics approach and summarize human annotation findings.

### Slides:
* [Qualtrics demo](https://docs.google.com/presentation/d/1l6C7vLBxWBSMkX0qdfERPUoqEAgH09d-Awdsux62mms/edit#slide=id.p)

### Discussion:
* Helen discussed how Qualtrics "highlight text" questions can help scale human annotations (text chunks of conversation presented to participants and they can click on where topic changes occur)
* Have text boxes that appear to enter topic labels (1-2 word topics) which also serve as attention checks
* If no topic change point is indicated, enter topic label of the entire chunk of text
* If a topic change point is indicated, enter topic label of text before change point and after change point (we can check consistency across text chunks as attention check too)

### Next Steps:
* See if Claire can concatenate files and "re-sentencize" based on punctuation and use this to remove backchannels ("backbiter" files)
* Format text in Qualtrics to indicate who is talking (either have speakers in different colors and/or turns on different lines)
* Send demo of Qualtrics survey (multiple forms) to candor channel for feedback
# Schedule a CANDOR-specific update meeting

## 12/07/23
**Meeting goals:** Check in about hidden topic markov model (HTMM) on CANDOR data from Claire and talk about scaling human annotations.

### Discussion:
* Claire applied HTMM to CANDOR data to look at utterance-level classification of topics
* 20 topics looked pretty good, and taking the quotient of the difference of a probability that a word appeared in a given topic vs. the average probability of the word appearing in all topics gave more idiosyncratic words in the resulting topics
* phi refers to the probability of each word in each topic, and the quotient highlights words that only appear once or twice in one topic and never appear in another topic
* the squared value of phi weights by actual probability in the topic, which might be a bit more useful
* trying to run this again after excluding 50ish most common words (i.e., stop words esque) 
* ultimately, we want the model to look as much like the human annotations as possible
* maybe take a sliding window approach - take the most frequent word in each window and see what is most common to determine that window's topic
* however, there's a statistical problem here - how can we do conversational topic modeling in a more nonparametric way given our unstructured conversations
* it might be cool to run a classification approach - take information from human annotations to guide a embedding model or topic model and align the data points around "known" data points (machine translation)

### Next Steps:
* Helen going to investigate how to scale up human annotations using Qualtrics
* Claire going to remove stop words from HTMM and try to get bigger chunks for classification

## 11/03/23
**Meeting goal:** Talk about annotations that Nick's team has been working on, talk about some common questions with annotations, and create a plan for next steps.

### Discussion:
* In the context of the CANDOR conversations, there is a lot in the NLP space that we can apply, but what are some things we can examine about the flow of conversations that isn't obviously quantifiable. 
* Annotations might give us better granularity and give us information to potentially train a model to apply to the conversation transcripts.
* Previous discussions between Robert, Nick, and Lily have questioned how people forage through conversation space to find information that people have in common, and how we are guided by goals that allow us to find the data needed to know what to say next in a conversation
* Importantly, these conversations in CANDOR are not guided by a specific task goal, which is different from conversations that aim to give directions, communicate specific information, etc.
* A lot of communication theory is derived from research on guided conversations, which is different from a lot of the conversations we have in everyday life.
* We're interested in examining topics in conversations because they allow us to examine some structure (i.e., introduce topic, discuss topic, close topic, introduce new topic) AND allow us to examine the content of what people are talking about
* Annotations will allow us to examine how people are moving in topic space and whether or not they are seeking things they have in common. How quickly are they moving through topics? Do they move faster through topics for things they don't have in common? Do they use topics they find they have in common as a means to move to the next topic they expect to have in common?
* This movement around topic space / finding things you "click" on with other people may play a role in establishing shared reality with your conversation partner. 

### Annotations:
* Nick's lab has started annotating a few CANDOR conversation transcripts
* Annotators have noticed that it can be difficult to establish boundaries between a hierarchy of topics (larger topic vs subtopic) and hard to determine boundaries when conversations loop back to previous topics
* Does a shift from broad to specific mean a topic change?
* Creating topic labels organically, not from a pre-determined list
* Annotators are working on the same transcripts, so we can see how consistent boundaries / labels of topics between the boundaries are
* Trying to force multidimensional conversations into a flat structure will undoubtedly lead to differences in granularity between annotators and differences in the fuzziness of topic boundaries (do they drift? do they clearly end?)
* What are the distributions of boundaries for each topic between annotators?
* How can we plot the trajectories of individual conversations?
* It's probably better to annotate at the fine-grain level - we can always go back and do a higher order clustering using these fine-grained topics (and it's much harder to go in the other direction)

### Next Steps:
* Using the annotations that Nick's team has done so far, examine the distribution of topic boundaries
* Gather annotations into one centralized location (google drive folder?); save raw transcription data and annotations
* Create a github repo to maintain version control and analysis scripts
* Establish a workflow for annotators
* Save annotation dataset using topic start time, topic label, topic time length
* Agreement between annotators can be determined using density plots - highest peak of density plots across topic boundaries
* Examine how long people spend in certain topics, and create a plot that could tell us when people move on quickly from topics. This could work in both directions - people could move on from a topic quickly when they don't find that "click" or they could not feel that click and then move on quickly
* Inspect inter-rater reliability on topic labels and topic switches!
* Helen starting to apply some of the hidden topic markov models that Claire sent to CANDOR conversation transcriptions

## 10/27/23
**Project arm goal:** Explore to what extent features of unstructured conversations predict the experience of shared reality between conversation partners.

### Discussion:
* Explore the uncontrolled conversational space in CANDOR conversations using unsupervised approaches (models) that are complemented by supervised annotation approaches (Nick Buttrick's team of RAs)
* Unsupervised approach can help identify change points between topics based on semantic/lexical distances of utterances
* Taking more of a top-down approach to identify coarser-grain topic level "chunks"
* Goal with the unsupervised approach is to identify change-points in conversations based on topic distances
* Simultaneously, with the supervised annotation approach, the goal is to create a change-point detection algorithm that we can fit to the annotations and fine-tune to explain the human annotations
* Also look at topic entropy?? And how that might influence conversations between strangers vs. those with friends (see Diana Tamir & Emma Templeton work)

### Action Steps (Helen): 
* Helen working with Claire to get hidden topic markov models and/or tile models (alternatively, use S-BERT version of tile model) to use on CANDOR data
* Once acquired, fit models to some example CANDOR conversations
* Create BERT visualizations using trajectory of topic vectors + t-sne to visualize conversation trajectories
* Investigate thresholds in vector distance that could be used to distinguish one topic from another topic
* Robert & Helen attending Nick's lab meeting 11/03 to talk about annotations

### Links Shared During Meeting:
* "Probing BERT’s priors with serial reproduction chains" - https://arxiv.org/pdf/2202.12226.pdf
* "Bayesian Surprise Predicts Human Event Segmentation in Story Listening" - https://osf.io/preprints/psyarxiv/qd2ra/
* "Entropy Rate Constancy in Text" - https://aclanthology.org/P02-1026.pdf