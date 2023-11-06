# CANDOR Meeting Notes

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

## 11/03/23
