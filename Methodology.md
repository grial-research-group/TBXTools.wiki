```TBXTools``` currently supports three different extraction methodologies: 
* Statistical
* Linguistic
* BERT-based

In the following subsections we describe how they work and their implementation.
To perform an extraction, the user must configure a `Methodology` object with the required parameters and pass it to the `Extractor`. Each extraction methodology and its configuration options are detailed in the following subsections.

## Statistical Terminology Extraction

The statistical methodology for terminology extraction is based on the calculation of **word $n$-grams**, that is, the combination of $n$ words occurring in a corpus. After this calculation, **filtering with stopwords** is performed, eliminating all the candidates beginning or ending with a word from a list of stopwords. To illustrate how statistical extraction works, consider the following example sentence:

`The causes of mental disorders are often unclear.`

First, we extract all word $n$-grams within a specified length range. For simplicity, we only consider bigrams in our example:

`The causes, causes of, of mental, mental disorders, disorders are, are often, often unclear, unclear .`

Next, we filter this list using a **stopwords** and also **punctuation** list. We maintain punctuation inside a candidate term (e.g. *E. coli*) but not at the beginning or end of it. Stopwords are words that do not appear at the beginning or at the end of a term. Some stopwords in English include:

`is, be, are, in, a, not, don't, will, the, such, often, of, for, by, etc...`

Applying this filter to our candidate list eliminates any bigram that starts or ends with a stopword or a punctuation mark, which leaves us a single valid candidate:

~~`The causes`~~, ~~`causes of`~~, ~~`of mental`~~, mental disorders, ~~`disorders are`~~, ~~`are often`~~, ~~`often unclear`~~, ~~`unclear .`~~

When scaled to a whole corpus, this process generates a comprehensive list of candidate terms. The candidate terms list is then sorted according to a specific statistical measure, usually the **frequency** of apparition. The candidate terms at the top of the list will be those with a higher frequency. Finally, a **manual revision** of the list of candidate terms must be performed to accept or reject the final ones.

<!-- (Por como está implementado hasta ahora aqui tendríamos que poner también el filtrado por innerstopwords- para catalan, french, english and spanish è nella funzione filterbystopwords) -->

### Implementation in `TBXTools`

<!-- To demonstrate how to perform a statistical extraction in `TBXTools`, consider the python script below.  -->
In this section, we will walk through the statistical extraction implementation step by step, breaking down the script into its key components and detailing each parameter used to configure both the `StatisticalMethodology` and the `Extractor`. 

<!-- ```python
from TBXTools import Extractor
from TBXTools.methodology import StatisticalMethodology

methodology = StatisticalMethodology(nmin=2, nmax=3, case_normalization=True)

extractor = Extractor(
    methodology=methodology,
    project_name="statistical-example",
    corpus="example-corpus.txt",
    language="english"
)

results = extractor.extract()
``` -->


<!-- #### Step-by-Step Explanation -->

1. **Imports** 

```python
from TBXTools import Extractor
from TBXTools.methodology import StatisticalMethodology
```

First, we import the `Extractor` from the root package and `StatisticalMethodology` from the methodology module.

2. **Configuring the Methodology Object**

```python
methodology = StatisticalMethodology(nmin=2, nmax=3, case_normalization=True)
```

We initialize the methodology object to define how candidate terms should be extracted, specifying the following parameters:

* `nmin`: minimum length of the word $n$-grams. 

* `nmax`: maximum length of the $n$-grams. 

For this example, we are choosing bigrams and trigrams (`nmin=2`, `nmax=3`).

* `case_normalization`: if `True`, performs case normalization by converting terms to lowercase while preserving fully uppercase tokens (e.g., acronyms such as *DSM* or *ADHD*). If a capitalized term exists as non-capitalized, the capitalized one will be deleted and the frequency of the non-capitalized one will be increased by the frequency of the capitalized.

To better understand how case normalization works, consider the following examples:

If `case_normalization=False`, capitalization differences create separate entries for the same term:

```
mental health f=111
Mental Health f=30
Mental health f=3
```
If `case_normalization=True`, these variants are merged into a single lowercase candidate, accumulating their frequencies:
```
mental health f=144
```

However, acronyms and fully uppercase tokens are preserved during normalization. For instance, given the candidate term *DSM criteria*, the acronym remains in uppercase while the rest of the term is lowercased:

```
DSM criteria f=144
```

<a id="statistical-extraction"></a>
3. **Initializing the Extractor**

```python
extractor = Extractor(
    methodology=methodology,
    project_name="statistical-example",
    corpus="example-corpus.txt",
    language="english",
    overwrite_project=True
)
```

We configure the `Extractor` for this specific execution as follows. For a detailed detailed explanation of the extractor's parameters, see the [Extractor](#extractor) section.

As covered in Section 1, the Extractor accepts both required and optional parameters. In this example, we specify all mandatory arguments and include `overwrite_project` from the optional parameters to explicitly override its default behavior:

* `methodology`: Applies the methodology object configured in the previous step. In this case the `StatisticalMethodology`.

* `project_name`: Sets a unique identifier for the project. In this case *"statistical-example"*.

* `corpus`: Points to the input text file (*"example-corpus.txt"*) from which terms will be extracted.

* `language`: Sets the language for the whole project. In this case **english**.

* `overwrite_project=True`: Overwrites any existing project with the same name. Since its default value is `False` (default), we explicitly set it to `True` here to force a fresh extraction.

4. **Running the Term Extraction** 

```python
results = extractor.extract(verbose=False)
```

We execute the term extraction pipeline according to the configured methodology.

We call the `.extract()` method passing `verbose=False` as an optional parameter and assign the output to the `results` object for downstream analysis.

* `verbose=False`: Suppresses detailed logs and progress updates during execution.

* `results:` Stores the extracted terminology list into a `Results` object for further processing.

#### Candidate Terms

By running the statistical extraction configured above, the system generates a list of raw candidate terms ordered by their corpus frequency. Below are the top candidate terms obtained from our example execution (generated using the `results.print_candidates()` method, which will be explored in depth later:

```
Top 10 candidate terms (n = 2):
term, n, frequency
bipolar disorder, 2, 270
mental health, 2, 144
united states, 2, 140
mental disorders, 2, 118
new york, 2, 107
mental illness, 2, 103
golden rule, 2, 83
mental disorder, 2, 76
major depressive, 2, 64
alcohol use, 2, 63
```
Once the extraction process is complete, the resulting candidates are stored inside the `Results` object. 
In the [Extraction Results](#extraction-results) section, we explore all the available methods and operations that can be performed on this object, including how to inspect candidate terms, export results, and apply filtering strategies to refine your candidate list.

## Linguistic Terminology Extraction

Linguistic terminology extraction is based on the search of certain **combinations of POS tags** in a text. 

To illustrate how linguistic extraction works, we use the same sample sentence as in the statistical extraction section:

```The causes of mental disorders are often unclear.```

To perform linguistic extraction, our corpus must first be **POS-tagged**. 

Below is our example sentence tagged using spaCy's `en_core_web_sm model`. The tagger processes each token and assigns three components: its word form, its lemma, and its corresponding POS tag (**Form|Lemma|POS**):

```The|the|DET  causes|cause|NOUN  of|of|ADP  mental|mental|ADJ  disorders|disorder|NOUN  are|be|AUX  often|often|ADV  unclear|unclear|ADJ```

Next, the system generates the tagged $n$-grams from the processed text. In this example, restricting the length to bigrams yields the following tagged candidates:
```
The|the|DET  causes|cause|NOUN

causes|cause|NOUN  of|of|ADP

of|of|ADP  mental|mental|ADJ

mental|mental|ADJ  disorders|disorder|NOUN

disorders|disorder|NOUN  are|be|AUX

are|be|AUX  often|often|ADV

often|often|ADV  unclear|unclear|ADJ

```
To instruct the system on which tag combinations to target and extract, we must supply a list of **linguistic patterns**. These patterns depend on both the target language and the specific domain of the corpus we are working on. 

In this example, we will focus on a simple *Adjective + Noun* (**#||ADJ #||NOUN**) pattern, though full-scale extractions typically rely on a more comprehensive list tailored to the target language and subject matter.

### Pattern syntax in `TBXTools`

`TBXTools` uses a very rich formalism for linguistic pattern expression. This formalism uses three fields: one for the **word form**, one for the **lemma** and one for the **POS tag**. The symbol *#* is used to specify which field will be extracted. 

This means that:

* **#||POS**: Uses the word form (e.g., #||ADJ #||NOUN).
* **|#|POS**: Uses the lemma (e.g., |#|ADJ |#|NOUN).


To illustrate how this works in practice, consider the tagged bigram `mental|mental|ADJ disorders|disorder|NOUN`:

* Applying the pattern |#|ADJ |#|NOUN extracts the lemmas: `mental disorder`
* Applying the pattern #||ADJ #||NOUN extracts the word forms: `mental disorders`

When scanning the sentence, the system compares the tagged $n$-grams against our pattern list, which, in our example, contains only the **#||ADJ #||NOUN** pattern.

Once it evaluates `mental|mental|ADJ disorders|disorder|NOUN`, it recognizes a match with the **#||ADJ #||NOUN** pattern and extracts `mental disorder` as a candidate term.


### Workflow Implementation in `TBXTools`

As described above, performing linguistic extraction requires:
* a **pre-tagged corpus** 
* a **predefined list of POS patterns**

Preparing these prerequisites can be a time-consuming process, as it typically involves running the entire corpus through an external NLP pipeline for POS tagging, as well as hand-crafting or acquiring a domain-specific set of linguistic patterns. 

`TBXTools` streamlines this workflow by handling both requirements automatically. It allows you to start the extraction process from a raw text corpus, automatically managing POS tagging through an integrated spaCy model. Furthermore, if you do not possess a predefined pattern list `TBXTools` can generate one for you. 

To learn patterns automatically, the system requires two elements: 

* the **tagged corpus** 
* a list of **known domain-specific terms** (referred to as **evaluation terms**).

In the following subsections, we will explore how the `LinguisticMethodology` class handles four core extraction scenarios. These scenarios depend entirely on your available data, specifically whether your corpus is already POS-tagged and whether you possess a pre-compiled list of patterns or you need TBXTools to generate one automatically.


### Scenario A: Generating Corpus and Patterns from Scratch

You can use this scenario when starting completely from raw inputs assets. `TBXTools` will automatically generate both required components for you:

* the **tagged corpus**: Generated from a raw, untagged corpus.
* the **linguistic patterns**: Learned automatically by cross-referencing the tagged corpus with your list of evaluation terms.

To demonstrate how to perform this extraction in `TBXTools`, consider the Python script below. We first present the complete code snippet and then walk through the implementation step by step, breaking down its key components. We will omit a detailed analysis of the `Extractor` class, as its configuration parameters remain identical to those used in the [statistical extraction](#statistical-extraction)  and explained in [Extractor](#extractor).

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    is_corpus_tagged=False, 
    evaluation_terms="evaluation_terms.txt")

extractor = Extractor(
    methodology=methodology,
    project_name="linguistic-example",
    corpus="raw_corpus.txt",
    language="english",
    overwrite_project=True
)

results = extractor.extract(verbose=False)
```

#### Step by step explanation

1. **Imports** 

```python 
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology
```

First, we import the `Extractor` and `LinguisticMethodology` classes from `TBXTools`.

2. **Configuring the Methodology Object**

```python
methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=False, 
    evaluation_terms="evaluation_terms.txt")
```
We initialize `LinguisticMethodology` using the following core parameters:

* `nmin`: Minimum lenght of the $n$-grams to consider. (here, $2$).

* `nmax`: Maximum lenght of the $n$-grams to consider. (here, $3$).

* `case_normalization`: When set to `True`, normalizes text to lowercase. This behaves identically to the case normalization applied during statistical extraction.

* `is_corpus_tagged`: Controls whether `TBXTools` needs to tag the input corpus. 
If set to `False` the system initializes the spacy model to POS tag the corpus. If set to `True`, the system skips the tagging step to save computational time when the input corpus is already tagged. In this scenario, it is set to `False` because, as we can see in the Extractor setup, we are providing a raw, untagged corpus (*"raw_corpus.txt"*).

* `evaluation_terms`: Points to a list of reference terms (e.g., *"evaluation_terms.txt"*) used to automatically learn POS patterns. `TBXTools` cross-references these terms with the tagged corpus to automatically infer and extract the corresponding POS patterns.

We can pass the evaluation terms as a *.txt* file or writing them as a python list directly into the code, like in the following example:

```python
evaluation_terms_list= ['mental disorder', 'major depression']

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=False, 
    evaluation_terms=evaluation_terms_list)
```

#### Handling Pattern Sources: Predefined vs. Learned

The LinguisticMethodology class supports two mutually exclusive parameters for handling POS patterns: 

* `evaluation_terms`: Used when you do not have a linguistic pattern list.

* `linguistic_patterns`: Used when you already know which pattern structures to target. You can pass a *.txt* file containing custom patterns or supply them directly as a python list of strings (e.g., `["|#|ADJ |#|NOUN", "#||ADJ #||NOUN"]`).

If one of these 2 parameters is omitted (or left `None`), the system simply ignores it and relies on the provided one. In Scenario A, for example, because we pass `evaluation_terms`, we leave `linguistic_patterns` unassigned so it falls back to its default value of `None`.

### Scenario B: Using Pre-existing Tagged Corpus and Linguistic Patterns

You can use this scenario if you already have both a POS tagged corpus and a set of predefined linguistic patterns.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=True, 
    linguistic_patterns="example_patterns.txt"
)

extractor = Extractor(
    methodology=methodology,
    project_name="linguistic-example",
    corpus="tagged-corpus.txt",
    language="english",
    overwrite_project=True
)

results = extractor.extract(verbose=False)
``` 

#### Key Differences in Implementation

From this scenario onword, we highlight only the parameters that differ from scenario A:

* `corpus="tagged-corpus.txt"`: The `Extractor` receives the pre-tagged corpus file directly.

* `is_corpus_tagged=True`: here is set to `True` since we are passing an already POS tagged corpus (e.g. *"tagged_corpus.txt"*)

* `linguistic_patterns`: We pass to the model the linguistic patterns that it is going to use to perform the extraction. This list of linguistic patterns can be passed to the model as a *.txt* file or it can be written directly into the python code in the following way:

```python
patterns_list= ['|#|NOUN |#|NOUN', '|#|ADJ |#|NOUN']

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=True,
    linguistic_patterns=patterns_list
    )
```

### Scenario C: Using Pre-existing Tagged Corpus and Generating Linguistic Patterns from Scratch

You can use this scenario when your corpus is already POS-tagged, but you lack predefined patterns and need TBXTools to infer them automatically from evaluation terms.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=True, 
    evaluation_terms="evaluation_terms.txt")

extractor = Extractor(
    methodology=methodology,
    project_name="linguistic-example",
    corpus="tagged-corpus.txt",
    language="english",
    overwrite_project=True
)

results = extractor.extract(verbose=False)
```
#### Key Differences in Implementation

Here, `is_corpus_tagged` remains `True`, but we pass `evaluation_terms` instead of `linguistic_patterns` so `TBXTools` can automatically learn the POS patterns.

### Scenario D: Using Pre-existing Linguistic Patterns and Generating Tagged Corpus from Scratch

You can use this scenario if you already have a fixed set of linguistic patterns, but need `TBXTools` to process a raw, untagged corpus to generate its tagged version.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    case_normalization=True,
    is_corpus_tagged=False, 
    linguistic_patterns="example_patterns.txt")

extractor = Extractor(
    methodology=methodology,
    project_name="linguistic-example",
    corpus="raw_corpus.txt",
    language="english",
    overwrite_project=True
)

results = extractor.extract(verbose=False)
```
#### Key Differences in Implementation

In this configuration, we supply a list of predefined `linguistic patterns`, but the parameter `is_corpus_tagged` is set to `False`, meaning that `TBXTools` automatically handles the POS-tagging phase internally.

### Running the Linguistic Extraction 

Just as with statistical extraction, we execute the process by calling the `.extract()` method and assigning its output to the `results` object for further processing:

```python
results = extractor.extract(verbose=False)
```
The `results` object stores all extracted candidates and allows us to interact with, analyze and filter the extracted candidate terms as we will explore in detail in [Results](#extraction-results).

## BERT-based extraction

This methodology models automatic terminology extraction as a token-level sequence labeling task using BIO tagging. A pre-trained BERT-based model is fine-tuned on an automatically annotated corpus to predict terms. We have implemented this methodology in the `BertMethodology` class from the `methodology` module. To make use of everything related to BERT models you first need to install the necessary dependencies (it is explained in 1. How to install TBXTools).

To use this methodology, we first need a fine-tuned model on terminology extraction using BIO labels. We can fine-tune a model using the `BertTrainer` class from the `trainer` module. For this, we will only need:
- A list of external terms.
- A corpus.  

First, the tool will lemmatize the corpus and the list of terms. Afterwards it will annotate the corpus by matching terms from the given list, that is, if a term from the list appears in the corpus, it will be labelled. Note that the lemmatized data is not used to train the model, only to generate the training labels. Once we run the training process, the labels are aligned to the raw corpus.

### Implementation in `TBXTools`

The workflow in this case is slightly different. First, we need to create a `BertTrainer` object and configure it. Then  we use the methods `annotate()` and `train()`. 

#### Annotation and training
This process can be done in one go, calling `annotate()` and `train()` at the same time in the same script. However, it can be done separately, since, once the data is annotated, it is saved into the database and can be accessed at any moment if we maintain the same `project_name`. This is useful for many reasons. If we intend to test different models on the same data, we do not need to annotate it repeatedly, saving precious time. In the following code snippets a two step process will be shown, for simplicity of presentation.

First we import and initialize the `BertTrainer` object. This object is similar to the `Extractor` object, in that we need to pass to it similar arguments. The ones that are unique to this class are:
- `external_terms`. The list of terms which will be used by the tool to annotate the corpus.
- `labeling_scheme`. The labeling scheme to annotate the data or train the model with. It defaults to BIO (at least BILOU will be supported in the future).
- `seed`. An integer to make the output deterministic. It is used when sampling data. Defaults to 123. 

Once we have configured our trainer, we can call `annotate()`. We can pass an integer to the `sample` argument of this method, which will sample that number of segments from the data, before annotating it. This is useful if our corpus is really big and we want to run some tests before annotating the whole data. 

```python
from TBXTools.trainer import BertTrainer

trainer = BertTrainer(
    project_name="wiki-bert-train",
    corpus="wikipedia-mental-health.txt",
    language="en",
    external_terms="wiki-terms-medicine.txt"
    )
    trainer.annotate()
```
Output:

```
Creating project: wiki-bert-train.sqlite
Loading data to database
Corpus loaded
External terms loaded from file
Running annotation

Tokenizing and lemmatizing segments: 100%|███████████████████████████████████████| 10375/10375 [00:47<00:00, 220.59it/s]
Lemmatizing and annotating external terms: 100%|█████████████████████████████████| 66503/66503 [01:46<00:00, 621.85it/s]
Annotating segments with BIO labels: 100%|████████████████████████████████████████| 10375/10375 [19:58<00:00,  8.66it/s]

10375 total segments annotated and saved to database.
9121 segments with terms.
1254 segments without terms.
```

Once the annotation process is done, we can see some information relative to our data. In this case we obtained 9121 segments with terms, which is the important part. Now we can look for a BERT-based model in Hugging Face. For this tutorial, we will be using the original  `bert-base-uncased`, which has good performance in English.

> Note that we are showcasing the process in two steps. If you are following the same process, now you have to remove the `annotate()` line so that it does not run. However, if you do not, the tool will raise an error to inform you and the data will not be lost. 

The `train()` method accepts several arguments:
- `model`. The Hugging Face name of the BERT-based model to be fine-tuned.
- `save_as`. Path of the model to save to disk. If we intend to save our fine-tuned model for further term extraction, we need to use this argument.
- `split`. If True, it will evaluate model performance using a 20% validation split of the data. Defaults to False.
- `expand_labels`. If True, assigns B labels to all the subwords of the first word and I to the remaining words/subwords, instead of assigning B only to the first subword token of the term. Defaults to False because we found better performance this way.
- `only_segments_with_terms`. If True, it will only use in training the segments that contain terms. In our case it would use the 9121 segments with terms of our data and ignore the ones without. It defaults to True.
- `sample`. Number of sentences to randomly sample out of the annotated data. Similar to the one in `annotate()`, but this one samples the already annotated data. Useful when we have a huge number of segments with terms and we want to test on a smaller sample of data.

It also accepts some important learning arguments, like the ones in `transformers`: learning rate (`lr`), batch size (`batch_size`), weight_decay (`weight_decay`), epochs (`epochs`), warmup ratio (`warmup_ratio`) and gradient accumulation (`gradient_accumulation`). For this example we are keeping the default arguments, except `split`. We are also saving it, in order to extract terms later on.

```python
model = "google-bert/bert-base-uncased"
trainer.train(model=model, save_as="tutorial-model", split=True)
```

>If no training arguments are passed, the tool will set some sensible defaults: `lr=5-e05`, `batch_size=16`, `weight_decay=0.01`, `epochs=3`, `warmup_ratio=0.0` and `gradient_accumulation=1`.

#### Fine-tuning results
Running `train()` produces the following output. Note that we have filtered out some background library logs to keep things easy to read.

```
Opening project: wiki-bert-train.sqlite
Running training

Initializing model:  google-bert/bert-base-uncased

Fetching data from database

Splitting training data into train (0.8) and eval (0.2)
Fine-tuning model
Parameters: lr = 5e-05, batch size = 16, weight decay = 0.01, warmup ratio = 0.0, epochs = 3

{'eval_loss': '0.8729', 'eval_precision': '0.7038', 'eval_recall': '0.7344', 'eval_f1': '0.7188', 'eval_runtime': '4.002', 'eval_samples_per_second': '456', 'eval_steps_per_second': '14.49', 'epoch': '1'}

Model saved as 'tutorial-model'
```

Even though the default training epochs parameter is 3, we are only showing metrics of the first one, since it is the best result and the best result is always the one that is saved to disk. We can see precision and recall are well balanced and the F1-score is pretty good, 0.72. However, we now need to test the model.

### Extraction
Once our model has been fine-tuned, we can run the extraction. The workflow is the same as the other two methodologies, although this time we will be using the class `BertMethodology`.
```python
from TBXTools import Extractor
from TBXTools.methodology import BertMethodology

methodology = BertMethodology(model="tutorial-model")

extractor = Extractor(
    project_name="bert-test-example",
    methodology=methodology,
    corpus="example-eval-corpus.txt",
    language="english")

results = extractor.extract()
```