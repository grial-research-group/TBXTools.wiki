This tutorial showcases in detail all the functionalities implemented in `TBXTools`. For a short introduction you can check [2. Getting started](https://github.com/grial-research-group/TBXTools/wiki/2.-Getting-started).

The tutorial is primarily divided in three sections, each for one of the classes that users need to interact with:

- Extractor
- Methodology
- Results

The `Extractor` and `Methodology` classes go hand in hand, whereas `Results` handles the postprocessing of candidate terms once the extraction has been executed. `Extractor` is the main class users interact with and needs to be imported directly from the root package. A `Methodology` object needs to be imported from the `methodology` module and passed to the `Extractor`. Currently, `TBXTools` supports the following methodologies: statistical (`StatisticalMethodology`), linguistic (`LinguisticMethodology`), and BERT-based (`BertMethodology`).

> **Data**
>  
> To ensure full reproducibility, all code snippets, frequency counts, and step-by-step postprocessing output logs shown throughout this tutorial are generated using a a mental health corpus compiled from the Wikipedia [Mental health](https://en.wikipedia.org/wiki/Category:Mental_health) category, and a external list of terms compiled from [IATE](https://iate.europa.eu/home), from the *health* domain.
>
> If you wish to replicate the exact results step-by-step, or take a detailed look into the data, you can download it directly from our repository:
> * **Sample corpus**: [`wikipedia-mental-health.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wikipedia-mental-health.txt)
> * **Reference terms**: [`iate-terms-medicine-en.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wiki-terms-medicine-en.txt)
> * **TSR terms**: [`tsr-terms.txt`](https://github.com/grial-research-group/TBXTools/tutorial/wiki-tsr-terms.txt)

# Extractor

The `Extractor` is one of the main objects users need to interact with. It needs to be initialized with at least four arguments:

- `project_name`: the name of the database where everything will be saved.
    - A SQLite database is implemented primarily to be able to work with big corpora. This is also useful because, once the extraction has been done, the results (among other things) are saved to the database. This allows users to easily recover results from past extractions without having to run them again. Projects can also be easily shared just by sharing the .sqlite file.
- `methodology`: this argument takes a `Methodology` object, i.e., statistical, linguistic or BERT-based. You can read more about this in the [Methodology](#Methodology) section.
- `corpus`: the text corpus used as the source for terminology extraction. A list of corpora can also be passed, e.g. `corpora = ["corpus1.txt", "corpus2.txt"]`.
- `language`: the language of the corpus. This argument accepts language names (`English`, `Catalan`) or ISO codes (`en`, `eng`, `ca`, `cat`).

The class also accepts some additional optional arguments:
- `stopwords`: the tool imports by default a list of stopwords, in the language passed in the `language` argument, from `spaCy`. However, if the chosen language is not supported by this library (check language support [here](https://spacy.io/usage/models/#languages)), you will need to use your own list of stopwords . 
    - If you wish to use your own list anyway, you can also pass your own list. This argument accepts a text file with a stopword in each line.
- `inner_stopwords`: the tool comes with a list of inner stopwords, i.e., stopwords that appear inside multi-word terms, for only four languages: Catalan, Spanish, English, and French. If you have a list of inner stopwords, you can pass it to the argument. It accepts a text file with an inner stopword in each line.
- `overwrite_project`: if `False`, it fetches the results from the database, if it exists and it contains extraction results. This configuration allows for easy recovery of past extractions, without the need to run them again. However, if you wish to change the configuration in the `Extractor` or in the `Methodology` objects and maintain the same project name, it should be set to `True`. It is `False` by default.

Available methods:
- `add_stopwords()`: updates the list of stopwords in the project. It accepts a list of strings and adds each one to the list of stopwords to be used by the tool. This is useful to filter out specific words from specialized corpora.
- `add_inner_stopwords()`: updates the list of inner stopwords in the project. It works like the previous method.
- `extract()`: runs the automatic terminology extraction process. This method returns a `Results` object, that can be interacted with for further postprocessing of candidate terms. You can read more about it in the [Results](#results-class) section.

# Methodology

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

# Results

The `extract()` method generates a `Results` object. This object stores all the extracted candidates and serves us as our primary interface to interact with the extracted data. On this `Results` object, we can execute several inspection and filtering methods.

## Inspecting the data


1. `summary()`:

aaaa

2. `print_candidates()`: displays in the terminal a formatted list of the top extracted candidate terms.

```python
results.print_candidates(limit=20, n=2, verbose=True)
```
**Optional parameters**:

* `limit`: The maximus number of terms to display (Default: `20`).
* `n`: Filters candidates to a specific $n$-gram length.
* `verbose`: When set to `True`, includes $n$-gram length and frequency statistics in the output. Default to `False`.

**Example output**:
```
Top 20 candidate terms (n = 2):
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
nervous system, 2, 54
depressive disorder, 2, 54
major depression, 2, 43
jacques lacan, 2, 40
insanity defense, 2, 38
wernicke's aphasia, 2, 37
university press, 2, 37
et al, 2, 36
alcoholics anonymous, 2, 36
depressive episodes, 2, 36
```

<!-- 2. `ngrams()`

Retrieves the raw list of generated $n$-grams.

```python
print(results.ngrams(20)) # Explicitly passing limit=20 for clarity
```
**Sample Output**:

```
['of the', 'in the', 'to the', 'and the', 'such as', 'as a', 'to be', 'on the', 'is a', 'bipolar disorder', 'that the', 'of a', 'for the', 'with the', 'by the', 'may be', 'in a', 'is the', 'has been', 'associated with']

```
3. `tokens()`

Retrieves the raw list of tokens extracted from the corpus.

```python
print(results.tokens())
```
**Sample output**
```
['the', 'of', 'and', 'to', 'in', 'a', 'is', 'as', 'that', 'with', 'or', 'for', 'The', 'by', 'are', 'be', 'on', 'was', 'disorder', 'have']
```

4. `tagged_ngrams()` 

(Only in the case of `LinguisticMethodology`)

Retrieves the list of POS-tagged $n$-grams from the corpus.
```python
print(results.tagged_ngrams())
```
**Sample Output**

```
['of|of|ADP the|the|DET', ',|,|PUNCT and|and|CCONJ', 'in|in|ADP the|the|DET', ',|,|PUNCT the|the|DET', ')|)|PUNCT ,|,|PUNCT', 'to|to|ADP the|the|DET', ')|)|PUNCT .|.|PUNCT', 'such|such|ADJ as|as|ADP', 'and|and|CCONJ the|the|DET', ',|,|PUNCT which|which|PRON', 'as|as|ADP a|a|DET', 'to|to|PART be|be|AUX', ',|,|PUNCT or|or|CCONJ', '"|"|PUNCT .|.|PUNCT', 'on|on|ADP the|the|DET', ',|,|PUNCT a|a|DET', 'bipolar|bipolar|ADJ disorder|disorder|NOUN', ',|,|PUNCT "|"|PUNCT', ',|,|PUNCT but|but|CCONJ', 'is|be|AUX a|a|DET']
``` -->

## Postprocessing candidate terms

So far we have covered the basic procedure for term extraction. However, several postprocessing strategies can be implemented to refine candidate quality. These filtering strategies include:
`regex_exclusion`, `nest_normalization`, `lemmatization` and `tsr`. These filtering methods are applied directly to the `Results` object. 

Applying these strategies is entirely optional, depending on your specific needs and data. You can choose to skip postprocessing altogether, apply all strategies, or selectively run only a subset of them. However, whenever multiple filters are applied, **users need to give serious thought to the execution order of these methods**. Given that each method directly modifies the internal state of the `Results` object, executing them in a different sequence can alter term counts or eliminate candidates prematurely.

### Regular expressions exclusion

The `regex_exclusion()` method removes candidate terms that match specific regular expressions. This filtering strategy is particularly useful for filtering out unwanted recurring patterns or noise from your candidates list.

**Parameters**:

* `regexes`: accepts a path to a text file (e.g., *regexes.txt*) or a Python list of strings (e.g., `[".+ health", ".+ diseases"]`).

* `mode`: defines how strictly patterns are matched. 
    * `strict` (Default): Requires a full-string match (`re.fullmatch()`) and an exact token count (word $n$-gram) match. It removes only complete matches, leaving intact longer phrases that contain the pattern.
    
    * `flexible`: uses substring searching (`re.search()`). It removes any candidate term that contains the regex pattern anywhere within it, regardless of the term's overall length.

* `verbose`: if `True`, displays real-time progress and logs of each excluded candidate alongside the matching regex. Defaults to False.

In this example we use `mode="strict"` (this is not necessary as `strict` is the default mode, but for the sake of the example we specify it) with the a single regex pattern `regexes = [".+ health"]`. This regular expression matches any sequence of one or more characters `.+` followed by a space and the word `health`.

```python
regexes = [".+ health"]
results.regex_exclusion(regexes=regexes, mode="strict", verbose=True)
```

Depending on the chosen `mode`, this pattern behaves as follows:

* Under `mode="strict"`: it removes exact matches like `mental health`, but keeps longer phrases like `mental health system` given that the lengths do not match because of the extra token (*system*).

* Under `mode="flexible"`: it removes both `mental health` and `mental health system` because the pattern `.+ health` appears within both candidates.

When `verbose=True` is enabled, the output will look like this: 
```
Exclusion regexes loaded
Applying regex exclusion: 0%|                                                            
'mental health' removed by: .+ health
'world health' removed by: .+ health
'public health' removed by: .+ health
'related health' removed by: .+ health
'general health' removed by: .+ health
'truven health' removed by: .+ health
'overall health' removed by: .+ health
Applying regex exclusion: 100%|  
Excluded 7 terms
```

### Nested frequency normalization

The `nest_normalization()` method normalizes candidate term frequencies by accounting for nested subterms. 

**Parameters**:

- `percent`: sets the width of a compatibility interval. Defaults to 10.

- `verbose`: if `True`, displays real-time progress and logs of each removed candidate. Defaults to False.

When extracting candidate terms, shorter subterms are often naturally contained within longer phrases, for example:

```
term, n, frequency
major depressive disorder, 3, 40
depressive disorder, 2, 54
```
Out of the 54 occurrences of *depressive disorder*, 40 overlap with the longer phrase *major depressive disorder*. Without nested frequency normalization, *depressive disorder* retains its full count of 54, assuming every occurrence was independent.

This method evaluates this overlap using the `percent` parameter. Depending on where the longer term's frequency falls relative to this interval, we can expect three different outcomes:

* Case 1: **Partial subtraction** 

    Initial frequencies:
    ```
    term, n, frequency
    major depressive disorder, 3, 40
    depressive disorder, 2, 54
    ```
    By setting `percent=40`, the interval expands enough to include the frequency of 40. The algorithm detects a strong nesting dependency between the 2 terms and subtracts 40 from 54.

    ```python
    results.nest_normalization(percent=40)
    ```
    Result:
    ```
    term, n, frequency
    major depressive disorder, 3, 40
    depressive disorder, 2, 14
    ```
    The frequency of depressive disorder is reduced from 54 to 14 to reflect its true standalone frequency.

* Case 2: **Complete removal (frequency drops to zero)**

    Initial frequencies:
    ```
    term, n, frequency
    mental health disorders, 3, 5
    health disorders, 2, 5
    ```

    Because both terms have identical frequencies (5), the longer term falls well within the compatibility interval. The nested frequency subtraction reduces *health disorders* to 0, causing it to be filtered out entirely.

    ```python
    results.nest_normalization(percent=NO SE QUÉ PERCENT HAS USADO, verbose=True)
    ```
    Output:
    ```
    Removed 'health disorders' because normalized frequency became 0
    ```

* Case 3: **No subtraction (outside interval)**

    Initial frequencies:
    ```
    term, n, frequency
    major depressive disorder, 3, 40
    depressive disorder, 2, 54
    ```
    In this case, using the default `percent=10`, the frequency of *major depressive disorder* (40) falls outside the compatibility interval for *depressive disorder* (54). Because the longer term's count is too far below the required range, the algorithm assumes depressive disorder frequently occurs independently in other contexts and leaves its original frequency untouched.

    Results after applying `nest normalization`:
    ```
    term, n, frequency
    major depressive disorder, 3, 40
    depressive disorder, 2, 54
    ```

### Lemmatization
The `lemmatization` method performs lemmatization on all candidate terms, reducing inflected forms to their lemma and merging duplicates by summing their frequencies.
```python
results.lemmatization()
```
Initial frequencies:
```
term, n, frequency
mental disorder, 2, 76
mental disorders, 2, 118
```
After applying `lemmatization`:

```
term, n, frequency
mental disorder, 2, 194
```
The token *mental* remains unchanged, while the plural token *disorders* is reduced to its singular lemma *disorder*. This turns *mental disorders* into *mental disorder*, allowing both candidates to merge into a single entry with a combined frequency.

### Token Slot Recognition (TSR)

TSR is a **filtering strategy** based on [terminological tokens](#terminological-tokens) which is used to **rank** the extracted candidate terms. Unlike **raw frequency ranking**, TSR prioritizes candidates whose constituent tokens match known terminological tokens by placing true domain terms at the top of the candidate list. Since the extracted candidates always require manual verification by experts, this filtering method significantly reduces the total candidate volume allowing specialists to complete final validation easily and quickly.

**How does it work?**

This filtering method is based on the hypothesis that complex terms are formed by tokens that tend to appear in the same position in other complex terms. To apply it, we need a set of **reference terms** to extract known terminological tokens. These terms can come from a terminological database for the language and subject. If no database is available, you can perform an initial extraction without TSR filtering to gather a small seed list, which is the exact strategy used in this tutorial. Below is the list of 15 reference terms that we will use. These reference terms share the same language and subject area as our corpus, making them ideal seed data for the algorithm:

<a id="tsr-terms"></a>
```
bipolar disorder
substance use
sleep apnea
psychiatric diagnosis
mental health service
health service
health professional
risk factor
major depression
mental health problem
health problem
mood disorder
neurodevelopmental disorder
control disorder
psychotic disorder
```


<a id="terminological-tokens"></a>
The TSR filtering strategy is based on the concept of **terminological token**, that is, a token of a term (or the whole term in the case of unigram terms). To analyze multi-word units, the algorithm breaks down each candidate according to its length ($n$-gram structure) and maps every token to its corresponding positional slot:

* a **unigram term** is formed by a token that can be the **first token** of a term (FT) or the **last token** of a term (LT) depending on the language. (e.g., in English *depression* in *chronic depression* acts as LT, whereas in Italian *depressione* in *depressione cronica* acts as FT)

* a **bigram term** is formed by **FT LT**: (e.g., in *bipolar disorder*, *bipolar* is FT and *disorder* is LT)

* a **trigram term** is formed by **FT MT LT**, where MT is the middle token of a term. (e.g., in *mental health service*, *mental* is FT, *health* is MT, and *service* is LT)

The algorithm reads the terminological tokens from a list of already known terms (our list of [TSR terms](#tsr-terms)) and stores them in three different stacks taking into account their position in the terminological unit:

* **First Tokens Stack (FTS)**: stores terminological tokens appearing in the first position of the reference terms.

* **Middle Tokens Stack (MTS)**: stores terminological tokens appearing in any position other than the first or the last of the reference terms.

* **Last Tokens Stack (LTS)**: stores terminological tokens appearing in the last position of the reference terms.

>The debug outputs shown below were generated specifically for this tutorial to explain the algorithm's decision-making process. They won't be printed in your console.

From our initial list of [TSR terms](#tsr-terms) we will obtain the following stacks:

<a id="positional-stacks"></a>

```
[DEBUG] Extracting components from 18 reference tsr_terms...

[DEBUG] Initial TSR Vocabulary:
  • First (15): ['american', 'bipolar', 'control', 'health', 'latin', 'major', 'mental', 'mood', 'neurodevelopmental', 'psychiatric', 'psychotic', 'risk', 'sleep', 'substance', 'use']
  • Middle (2): ['american', 'health']
  • Last (10): ['apnea', 'community', 'depression', 'diagnosis', 'disorder', 'factor', 'problem', 'professional', 'service', 'use']
```

Once the initial positional stacks are populated, the TSR method evaluates each candidate term based on its constituent tokens. 

In this example, running a statistical extraction of bigrams and trigrams on our corpus would yield 6031 candidate terms. To keep our explanation clear and make the step-by-step debug logs easy to follow, we selected only the top 20 candidate terms by frequency as a sample dataset on which to perform the TSR filtering. The top 20 candidate terms are the following:

```
Top 20 candidate terms (n = 2):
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
nervous system, 2, 54
depressive disorder, 2, 54
major depression, 2, 43
jacques lacan, 2, 40
insanity defense, 2, 38
wernicke's aphasia, 2, 37
university press, 2, 37
et al, 2, 36
alcoholics anonymous, 2, 36
depressive episodes, 2, 36
```

**Parameters**

* `tsr_terms`: path to a plain text file or a Python list of strings (e.g., `["bipolar disorder", "mental health"]`). In our case, we will pass the [TSR terms](#tsr-terms) file that we detailed above.

* `mode`: the filtering strategy (`strict`, `flexible`, or `combined`). Default is `strict`.

* `max_iterations`: loop ceiling for recursion. Defaults to 10000000000 but the algorithm will naturally stop earlier once no new tokens are learned.

During execution, candidate terms are evaluated in descending order of frequency. When a candidate is accepted because at least one token matches, its remaining unknown tokens are immediately learned and appended to the stacks. This recursive expansion allows TSR to accept new candidates in subsequent iterations.

Let's go over the three filtering modes implemented in the `tsr()` method:

1. **Flexible Filtering**

    Using this mode, a candidate term is accepted as long as at least one of its tokens is present in the corresponding positional stack (FTS, MTS, or LTS).

    ```python
    results.tsr(tsr_terms="tsr-terms.txt", mode="flexible", max_iterations=10)
    ```

    * **Iteration 1: Evaluating Raw Candidates**

        >Note: To keep this explanation concise, the debug output below displays only a representative selection of evaluated candidates rather than all 28 items.

        ```
        ------------ ITERATION 1 ------------

        [ACCEPTED]  Candidate: 'bipolar disorder'
                    Match Detail: 
                    FIRST: 'bipolar' [OK] 
                    LAST: 'disorder' [OK] 

        [ACCEPTED] Candidate: 'mental disorders'
                Match Detail: 
                FIRST: 'mental' [OK] 
                LAST: 'disorders' [FAIL]
        
        [REJECTED] Candidate: 'university press'
                Match Detail: 
                FIRST: 'unites' [FAIL] 
                LAST: 'states' [FAIL]

        [ACCEPTED]  Candidate: 'et al'
                    Match Detail: 
                    FIRST: 'et' [FAIL] 
                    LAST: 'al' [FAIL]
        ```
        The decisions made during Iteration 1 rely directly on matching candidate tokens against our initial [positional stacks](#positional-stacks).

        For example, *university press* is rejected because *university* is not present in the First Tokens Stack and *press* is not in the Last Tokens Stack. Conversely, *mental disorders* is accepted because *mental* exists in the First Tokens Stack; in Flexible mode, a candidate needs only a single token matching its corresponding positional slot to be approved.

        ```
        --> ITERATION 1 SUMMARY:
        • Candidates accepted in this iteration: 10

        • Newly learned tokens:
        - First:  ['alcohol', 'depressive']
        - Last:   ['health', 'disorders', 'illness' , 'depressive', 'episodes']

        • Continue to next iteration? -> True
        ```
    * **Iteration 2: Re-evaluating Rejected Candidates with Expanded Stacks**

        In Iteration 2, the algorithm attempts to evaluate the remaining candidates:

        <a id="below"></a>
        ```
        ------------ ITERATION 2 ------------
        [REJECTED] Candidate: 'united states'
                Match Detail: 
                FIRST: 'united' [FAIL] 
                LAST: 'states' [FAIL]

        [REJECTED] Candidate: 'nervous system'
                Match Detail: 
                FIRST: 'nervous' [FAIL] 
                LAST: 'system' [FAIL]
        ```

        ```
        --> ITERATION 2 SUMMARY:
        • Candidates accepted in this iteration: 0
        • Newly learned tokens: First=[] | Middle=[] | Last=[]
        • Continue to next iteration? -> False
        ```

        Since no new candidates were accepted and no new tokens were learned, the loop terminates.

        **Final Retained Candidates (10 promoted)**:

        <a id="flexible-output"></a>
        ```
        term, n, frequency
        bipolar disorder, 2, 270
        mental health, 22, 144
        mental disorders, 2, 118
        mental illness, 2, 103
        mental disorder, 2, 76
        major depressive, 2, 64
        alcohol use, 2, 63
        depressive disorder, 2, 54
        major depression, 2, 43
        depressive episodes, 2, 36
        ```

        At the end of this process, the flexible TSR filter successfully promoted 10 high-confidence candidates out of the initial 20. 
        The filtered list now consists entirely of domain-specific terms. High-frequency but off-topic terms, such as *"new york"* (107), *"united states"* (140), *"jacques lacan"* (40), and *"et al"* (36), were successfully excluded.
        By filtering out generic terms, TSR ensures that only terms relevant to the target domain (*Mental Disorders*) are retained. This reduction makes it easier and faster for a domain specialist to perform final manual validation.

2. **Strict Filtering**

    In strict mode, partial matching is not permitted: a term candidate is retained only if all of its constituent tokens match their corresponding positional stacks (FTS, MTS, and LTS).

    ```python
    results.tsr(tsr_terms="tsr-terms.txt", type="strict", max_iterations=10)
    ```

    Because every token in an accepted candidate must already exist in the initial reference stacks, no new tokens are ever learned. Consequently, the vocabulary cannot expand recursively across iterations. Using our small 18-term seed list on the candidate batch reveals how strict filtering behaves:
    ```
    ------------ ITERATION 1 ------------
    [ACCEPTED] Candidate: 'bipolar disorder'
            Match Detail: 
            FIRST: 'bipolar' [OK] 
            LAST: 'disorder' [OK]

    [REJECTED] Candidate: 'mental health'
            Match Detail: 
            FIRST: 'mental' [OK] 
            LAST: 'health' [FAIL]

    [REJECTED] Candidate: 'mental disorders'
            Match Detail: 
            FIRST: 'mental' [FAIL]
            LAST: 'disorders' [FAIL]

    --> ITERATION 1 SUMMARY:
    • Candidates accepted in this iteration: 3
    • Newly learned tokens: First=[] | Middle=[] | Last=[]
    • Continue to next iteration? -> True
    ```
    Notice the key difference from the ``flexible`` mode:

    * *bipolar disorder* [ACCEPTED]: Both *bipolar* (FTS) and *disorder* (LTS) are present in the initial reference stacks, satisfying the strict condition.

    * *mental health* [REJECTED]: While *mental* exists in FTS, *health* is not present in the initial LTS. In Flexible mode, this candidate was accepted because a single matching token was sufficient. In Strict mode, it fails completely.

    ```
    ------------ ITERATION 2 ------------
    --> ITERATION 2 SUMMARY:
    • Candidates accepted in this iteration: 0
    • Newly learned tokens: First=[] | Middle=[] | Last=[]
    • Continue to next iteration? -> False
    ```
    Because Iteration 1 learned zero new tokens, Iteration 2 finds no new matches and the process halts immediately.

    ```
    Candidate terms (n = 2):
    term, n, frequency
    bipolar disorder, 2, 270
    mental disorder, 2, 76
    major depression, 2, 43
    ```

    In our small demonstration, ``strict`` mode retained only 3 candidate out of 20 because we intentionally used a minimal 18-term seed file. However, when analyzing large corpora with comprehensive terminological databases ``strict`` mode provides high precision. When applied to the full dataset used throughout this wiki, ``strict`` TSR filtering reduced the raw extraction from 6,031 candidates down to 2,599 high-precision terms.

3. **Combined Filtering**

    ```python
    results.tsr(tsr_terms="tsr-terms.txt", type="combined", max_iterations=10)
    ```

    Combined TSR filtering is a hybrid approach designed to balance precision and recall.

    Instead of choosing between a strict or flexible strategy, the algorithm splits the execution into two phases:

    * First Pass (Strict Mode): Runs a strict evaluation to extract only candidate terms that perfectly match all positional slots. This ensures that top-ranked terms have maximum precision.

        **Iteration 1: Strict Mode**


        ```
        ------------ ITERATION 1 (Strict) ------------
        [ACCEPTED] Candidate: 'bipolar disorder'
                Match Detail: 
                FIRST: 'mental' [OK] 
                LAST: 'disorder' [OK]

        [REJECTED] Candidate: 'mental health'
                Match Detail: 
                FIRST: 'mental' [OK] 
                LAST: 'health' [FAIL]

        --> ITERATION 1 SUMMARY:
        • Candidates accepted in this iteration: 3
        • Newly learned tokens: First=[] | Middle=[] | Last=[]
        • Continue to next iteration? -> True
        ```


    * Subsequent Passes (Flexible mode): Switches to flexible mode, accepting candidates with at least one token match. This triggers iterative token learning to expand coverage and capture a broader set of valid terminology.


        **Iteration 2: Transition to Flexible Mode**

        ```
        ------------ ITERATION 2 (Flexible) ------------
        [ACCEPTED] Candidate: 'mental health'
                Match Detail: 
                FIRST: 'mental' [OK] 
                LAST: 'health' [FAIL]
        ```

        As seen previously, *"mental health"* was rejected in Pass 1 because strict mode required all tokens to match; it is now accepted in flexible mode because a single matching token in the right position (in this case, *"mental"*) is sufficient to promote a candidate term.

        ```
        --> ITERATION 2 SUMMARY:
        • Candidates accepted in this iteration: 7
        • Newly learned tokens:
            - First: ['alcohol', 'depressive']
            - Middle: []
            - Last: ['health', 'disorders', 'illness', 'depressive', 'episodes']
        • Continue to next iteration? -> True
        ```

    **Following Iterations: Re-evaluation & Convergence**

    With newly learned tokens added to the stacks, the remaining candidates are re-evaluated in descending frequency order until no new tokens are discovered. The output yields 10 retained candidates (matching flexible mode's total volume), but ensures top-ranked strict terms are prioritized at the top of the list.

    ```
    Candidate terms (n = 2):
    term, n, frequency
    bipolar disorder, 2, 270
    mental disorder, 2, 76
    major depression, 2, 43
    mental health, 2, 144
    mental disorders, 2, 118
    mental illness, 2, 103
    major depressive, 2, 43
    alcohol use, 2, 63
    depressive disorder, 2, 54
    depressive episodes, 2, 36
    ```

    **Why Use Combined TSR Filtering?**

    Strict filtering provides high precision by enforcing exact pattern alignment, whereas flexible filtering maximizes recall by capturing a larger volume of candidates. Combined TSR filtering offers the best of both worlds by running strict filtering first, then using flexible filtering to expand the search.

    The key advantage of this strategy lies in candidate ranking. By running strict filtering first, high-precision terms that match the seed structure completely are guaranteed to be prioritized at the head of the output list before broader terms enter during the flexible phase.

    >On small sample datasets like the one used in this tutorial, the ranking impact may appear subtle, but on larger corpora, prioritizing strict terms significantly improves top-tier precision.

### Declension normalization


### Saving candidate terms to disk
```python
results.save_candidates("candidates.txt")
```
Candidates can be saved in .txt, .csv, and .xlsx changing the file extension.

Results can also  be inspected at any time with the following methods, depending on the methodology:


# Datasets

The `datasets` module implemented in the tool supports functions to load human-annotated datasets for ATE to quickly evaluate the implementation of, specially, BERT-based models. These datasets are packaged with the tool in JSONL, and are loaded using `pandas`. These datasets are ready to be used with the tool for training, validating, and evaluating (specially) BERT-based models, although they might prove useful to test other methodologies and postprocessing methods or prototype. 

Currenly, only the [DETECH26](https://github.com/gmdn/DETECH2026) dataset is available. Each dataset contains three attributes:

- `df`: contains a `pandas` dataframe.
- `golden_labels`: contains the annotated terms of each segment in the corpus.
- `corpus`: contains the segmented corpus.

The split can be accessed by passing either `"test"` or `"train"` to the `split` argument of the load function

```python
from TBXTools.datasets import load_detech26

detech = load_detech26(split="train")

print(detech.df)
```

Output:

```
         id                                            segment                                              terms
0    mh_125  The role of gut microbiota in the pathogenesis...  [gut microbiota, pathogenesis, treatment, post...
1     mh_75  The relationship between sleep, gut microbiota...  [sleep, gut microbiota, metabolome, patients, ...
2     mh_34  The role of vitamin D in depression and anxiet...  [vitamin D, depression, anxiety disorders, men...
3    mh_578  A possible role for pollutants in mental disor...     [pollutants, mental disorders, gut microbiota]
4    mh_619  The "systems approach" to treating the brain: ...  [treating, brain, developmental psychopharmaco...
..      ...                                                ...                                                ...
535  pa_325  Vancomycin Pretreatment on MPTP-Induced Parkin...  [Neuroprotection, Inflammation, Brain, Gut, gu...
536  pa_309  Gut microbiota of Parkinson's disease in an ap...  [Gut microbiota, Parkinson's disease, patients...
537   pa_86  Gut microbiome alpha-diversity is not a marker...  [Gut microbiome alpha-diversity, Parkinson's d...
538  pa_235  Unraveling the gut-brain axis: the impact of s...  [gut-brain axis, nutrition, Parkinson's diseas...
539   pa_69  Interplay of gut microbiota and oxidative stre...  [gut microbiota, oxidative stress, neurodegene...

[540 rows x 3 columns]
```