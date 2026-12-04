In the previous section, ([Extractor](https://github.com/grial-research-group/TBXTools/wiki/Extractor)), we introduced the `Extractor` class. Users need to pass a `Methodology` class to the `methodology` argument of the `Extractor`, which can be imported from the `methodology` argument of the tool:

```python
from TBXTools.methodology import StatisticalMethodology
```

Once the class is imported, it needs to be initialized and configured. In this case, since we are using `StatisticalMethodology`, we only need to configure the minimum and maximum length of the word $n$-grams to extract from the corpus, using the `nmin` and `nmax` arguments respectively:

```python
methodology = StatisticalMethodology(nmin=2, nmax=3)
```

Now we can pass it to our `extractor` and run the extraction:

```python
extractor = Extractor(
    project_name="wiki",
    methodology=methodology,
    corpus="wikipedia-mental-health.txt",
    language="en"
)

results = extractor.extract()
```

Three different extraction methodologies are currently supported in `TBXTools`: 
* Statistical (`StatisticalMethodology`)
* Linguistic (`LinguisticMethodology`)
* BERT-based (`BertMethodology`)

Each extraction methodology and its configuration options are detailed in the following sections.


# Statistical Terminology Extraction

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

## Implementation in `TBXTools`

This methodology is implemented in the `StatisticalMethodology` class from the `methodology` module. 

**Parameters**

* `nmin`: minimum length of the word $n$-grams. 

* `nmax`: maximum length of the $n$-grams. 

* `case_normalization`: if `True`, performs case normalization by converting terms to lowercase while preserving fully uppercase tokens (e.g., acronyms such as *DSM* or *ADHD*). If a capitalized term exists as non-capitalized, the capitalized one will be deleted and the frequency of the non-capitalized one will be increased by the frequency of the capitalized. Defaults to `True`.

    To better understand how case normalization works, you may consider the following examples:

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

Once everything has been configured, we may run the extraction:
```python
from TBXTools import Extractor
from TBXTools.methodology import StatisticalMethodology

methodology = StatisticalMethodology(nmin=2, nmax=3)

extractor = Extractor(
    project_name="wiki-statistical",
    methodology=methodology
    corpus="wikipedia-mental-health.txt",
    language="en"
)

results = extractor.extract()
```

Once the extraction process is complete, the resulting candidates are stored inside a `Results` object returned by the `extract()` method. On this `Results` object, we can execute several inspection and filtering methods, detailed in the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section.

# Linguistic Terminology Extraction

Linguistic terminology extraction is based on the search of certain **combinations of POS tags** in a text. To illustrate how linguistic extraction works, we use the same sample sentence as in the statistical extraction section:

```The causes of mental disorders are often unclear.```

To perform linguistic extraction, our corpus must first be **POS-tagged**. Below is our example sentence tagged using `spaCy`'s `en_core_web_sm model`. The tagger processes each token and assigns three components: its word form, its lemma, and its corresponding POS tag (**Form|Lemma|POS**):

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

To instruct the system on which tag combinations to target and extract, we must supply a list of **linguistic patterns**. These patterns depend on both the target language and the specific domain of the corpus we are working on. In this example, we will focus on a simple *Adjective + Noun* (**#||ADJ #||NOUN**) pattern, though full-scale extractions typically rely on a more comprehensive list tailored to the target language and subject matter.

## Pattern syntax in `TBXTools`

`TBXTools` uses a very rich formalism for linguistic pattern expression. This formalism uses three fields: one for the **word form**, one for the **lemma** and one for the **POS tag**. The symbol **#** is used to specify which field will be extracted. 

This means that:

* **#||POS**: Uses the word form (e.g., `#||ADJ #||NOUN`).
* **|#|POS**: Uses the lemma (e.g., `|#|ADJ |#|NOUN`).
* **||#POS**: Uses the POS, but this is not used at any point in our implementation.


To illustrate how this works in practice, consider the tagged bigram `mental|mental|ADJ disorders|disorder|NOUN`:

* Applying the pattern `|#|ADJ |#|NOUN` extracts the lemmas: `mental disorder`
* Applying the pattern `#||ADJ #||NOUN` extracts the word forms: `mental disorders`

When scanning the sentence, the system compares the tagged $n$-grams against our pattern list, which, in our example, contains only the **#||ADJ #||NOUN** pattern. Once it evaluates `mental|mental|ADJ disorders|disorder|NOUN`, it recognizes a match with the **#||ADJ #||NOUN** pattern and extracts `mental disorder` as a candidate term.


## Implementation in `TBXTools`

This methodology is implemented in the `LinguisticMethodology` class from the `methodology` module. As described above, performing linguistic extraction requires:
* a **pre-tagged corpus** 
* a **predefined list of POS patterns**

Preparing these prerequisites can be a time-consuming process, as it typically involves running the entire corpus through an external NLP pipeline for POS tagging, as well as hand-crafting or acquiring a domain-specific set of linguistic patterns. `TBXTools` streamlines this workflow by handling both requirements automatically. It allows you to start the extraction process from a raw text corpus, automatically managing POS tagging through `spaCy`. Furthermore, if you do not possess a predefined pattern list `TBXTools` can generate one for you. 

To learn patterns automatically, the system requires two elements: 

* the **tagged corpus** 
* a list of **known domain-specific terms** (referred to as **evaluation terms**).

**Parameters**

* `nmin`: minimum lenght of the $n$-grams.
* `nmax`: maximum lenght of the $n$-grams.

* `case_normalization`: when set to `True`, normalizes text to lowercase. This behaves identically to the case normalization applied during statistical extraction.

* `is_corpus_tagged`: controls whether `TBXTools` needs to tag the input corpus. 
If set to `False` the system initializes the spacy model to POS tag the corpus. If set to `True`, the system skips the tagging step to save computational time when the input corpus is already tagged. In this scenario, it is set to `False` because, as we can see in the Extractor setup, we are providing a raw, untagged corpus (*"raw_corpus.txt"*).

* `evaluation_terms`: points to a list of reference terms (e.g., *"evaluation_terms.txt"*) used to automatically learn POS patterns. `TBXTools` cross-references these terms with the tagged corpus to automatically infer and extract the corresponding POS patterns. We can pass the evaluation terms as a *.txt* file or writing them as a python list of strings directly into the code.


**Handling Pattern Sources: Predefined vs. Learned** (will change)

The LinguisticMethodology class supports two mutually exclusive parameters for handling POS patterns: 

* `evaluation_terms`: Used when you do not have a linguistic pattern list.

* `linguistic_patterns`: Used when you already know which pattern structures to target. You can pass a *.txt* file containing custom patterns or supply them directly as a python list of strings (e.g., `["|#|ADJ |#|NOUN", "#||ADJ #||NOUN"]`).

    If one of these 2 parameters is omitted (or left `None`), the system simply ignores it and relies on the provided one. In Scenario A, for example, because we pass `evaluation_terms`, we leave `linguistic_patterns` unassigned so it falls back to its default value of `None`.

In the following subsections, we will explore how this class handles four core extraction scenarios. These scenarios depend entirely on your available data, specifically whether your corpus is already POS-tagged and whether you possess a pre-compiled list of patterns or you need `TBXTools` to generate one automatically.

### Scenario A: Generating Corpus and Patterns from Scratch

You can use this scenario when starting completely from raw inputs assets. `TBXTools` will automatically generate both required components for you:

* the **tagged corpus**: generated from a raw, untagged corpus.
* the **linguistic patterns**: learned automatically by cross-referencing the tagged corpus with your list of evaluation terms.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    evaluation_terms="evaluation_terms.txt"
)

extractor = Extractor(
    methodology=methodology,
    project_name="wiki-linguistic-a",
    corpus="wikipedia-mental-health.txt",
    language="english"
)

results = extractor.extract()
```

### Scenario B: Using Pre-existing Tagged Corpus and Linguistic Patterns

You can use this scenario if you already have both a POS tagged corpus and a set of predefined linguistic patterns. In this case, we are setting the `is_corpus_tagged` argument to `True`.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    is_corpus_tagged=True, 
    linguistic_patterns="example_patterns.txt"
)

extractor = Extractor(
    methodology=methodology,
    project_name="wiki-linguistic-b",
    corpus="wikipedia-mental-health.txt",
    language="english"
)

results = extractor.extract()
``` 

### Scenario C: Using Pre-existing Tagged Corpus and Generating Linguistic Patterns from Scratch

You can use this scenario when your corpus is already POS-tagged, but you lack predefined patterns and need `TBXTools` to infer them automatically from evaluation terms.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    is_corpus_tagged=True, 
    evaluation_terms="evaluation_terms.txt")

extractor = Extractor(
    methodology=methodology,
    project_name="wiki-linguistic-c",
    corpus="wikipedia-mental-health.txt",
    language="english"
)

results = extractor.extract()
```

### Scenario D: Using Pre-existing Linguistic Patterns and Generating Tagged Corpus from Scratch

You can use this scenario if you already have a fixed set of linguistic patterns, but need `TBXTools` to process a raw, untagged corpus to generate its tagged version.

```python
from TBXTools import Extractor
from TBXTools.methodology import LinguisticMethodology

methodology = LinguisticMethodology(
    nmin=2, 
    nmax=3, 
    linguistic_patterns="example_patterns.txt")

extractor = Extractor(
    methodology=methodology,
    project_name="wiki-linguistic-d",
    corpus="wikipedia-mental-health.txt",
    language="english"
)

results = extractor.extract()
```

Once both classes have been configured, we may run the extraction. Once the extraction process is complete, the resulting candidates are stored inside a `Results` object returned by the `extract()` method. On this `Results` object, we can execute several inspection and filtering methods, detailed in the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section.

# BERT-based extraction

This methodology models automatic terminology extraction as a token-level sequence labeling task using BIO tagging. A pre-trained BERT-based model is fine-tuned on an automatically annotated corpus to predict terms. To make use of everything related to BERT models you first need to install the necessary dependencies (this is explained in [How to install](https://github.com/grial-research-group/TBXTools/wiki/How-to-install)).

To use this methodology, we first need a fine-tuned model on terminology extraction using BIO labels. For this, we may use an already annotated corpus but we can also automatically anotate one with the tool. To annotate one with TBXTools we only need a list of external terms.

First, the tool will lemmatize the corpus and the list of terms. Afterwards, it will annotate the corpus by matching terms from the given list, that is, if a term from the list appears in the corpus, it will be labelled. Note that the lemmatized data is not used to train the model, only to generate the training labels. Once we run the training process, the labels are aligned to the raw corpus.

## Implementation in `TBXTools`

We have implemented this extraction methodology in the `BertMethodology` class from the `methodology` module. To fine-tune a model, we have to use the `BertTrainer` class from the `trainer` module, which we will do first.

### Using a raw corpus
The corpus we are using is not annotated, however the next section covers how to use an annotated corpus. 

**Annotation and training**  
This process can be done in one go, calling `annotate()` (to annotate the data) and `train()` (to fine-tune the model) at the same time in the same script. However, it can be done separately, since, once the data is annotated, it is saved into the database and can be accessed at any moment if we maintain the same `project_name`. This is useful for many reasons: if we intend to test different models on the same data, we do not need to annotate it repeatedly, saving precious time. In the following code snippets a two step process will be shown, for simplicity of presentation.

We will be using a function to split our data in train (0.85) and test (0.15). This function returns an object with which we can access each split through its attributes.

```python
from TBXTools.utils import train_test_split

corpus = train_test_split("wikipedia-mental-health.txt")
# We can access each split with corpus.train and corpus.test
```

First we import and initialize the `BertTrainer` object. This object is similar to the `Extractor` object, in that we need to pass to it similar arguments.

**Unique parameters**

- `external_terms`: the list of terms which will be used by the tool to annotate the corpus.
- `labeling_scheme`: the labeling scheme to annotate the data or train the model with. It defaults to BIO (BILOU will also be supported in the future).
- `seed`: an integer to make the output deterministic. It is used when sampling data. Defaults to 123. 

Once we have configured our trainer, we can call `annotate()`. We can pass an integer to the `sample` argument of this method, which will sample that number of segments from the data, before annotating it. This is useful if our corpus is really big and we want to run some tests before annotating the whole data. 

```python
from TBXTools.trainer import BertTrainer

trainer = BertTrainer(
    project_name="wiki-bert-train",
    corpus=corpus.train,
    language="en",
    external_terms="wiki-terms-medicine.txt",
)

trainer.annotate()
```
Output:

```
Creating project: wiki-bert-train.sqlite
Loading data to database
Segments loaded
Stopwords loaded
Inner stopwords loaded
External terms loaded from file
Running annotation

Tokenizing and lemmatizing segments: 100%|██████████| 8819/8819 [00:41<00:00, 214.58it/s]
Lemmatizing and annotating external terms: 100%|██████████| 66503/66503 [01:47<00:00, 619.27it/s]
Annotating segments with BIO labels: 100%|██████████| 8819/8819 [19:30<00:00,  7.54it/s]

8819 total segments annotated and saved to database.
7752 segments with terms.
1067 segments without terms.
```

Once the annotation process is done, we can see some relevant information relative to our data. In this case we obtained 7752 segments with terms, which is the important part. Now we can look for a BERT-based model in Hugging Face. For this tutorial, we will be using the original `bert-base-uncased`, which has good performance in English.

> Note that we are showcasing the process in two steps. If you are following the same process, now you have to remove the `annotate()` line so that it does not run. If you do not, the tool will raise an error to inform you and the data will not be lost. 

The `train()` method accepts several arguments:
- `model`: the Hugging Face name of the BERT-based model to be fine-tuned.
- `save_as`: path of the model to save to disk. If we intend to save our fine-tuned model for further term extraction, we need to use this argument.
- `split`: if True, it will evaluate model performance using a 20% validation split of the data. Defaults to `False`.
- `expand_labels`: if True, assigns B labels to all the subwords of the first word and I to the remaining words/subwords, instead of assigning B only to the first subword token of the term. Defaults to `False` because we found better performance this way.
- `only_segments_with_terms`: if True, it will only use in training the segments that contain terms. In our case it would use the 7752 segments with terms of our data and ignore the ones without. It defaults to `True`.
- `sample`: number of sentences to randomly sample out of the annotated data. Similar to the one in `annotate()`, but this one samples the already annotated data. Useful when we have a huge number of segments with terms and we want to test on a smaller sample of data.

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

Splitting training data into train (0.85) and val (0.15)
Train segments: 6589 - Val segments: 1163
Fine-tuning model
Parameters: lr = 5e-05, batch size = 16, weight decay = 0.01, warmup ratio = 0.1, epochs = 3

{'eval_loss': '1.038', 'eval_precision': '0.4556', 'eval_recall': '0.6852', 'eval_f1': '0.5473', 'eval_runtime': '2.668', 'eval_samples_per_second': '435.9', 'eval_steps_per_second': '13.87', 'epoch': '1'}

Model saved as 'tutorial-model'
```

Even though the default training epochs parameter is 3, we are only showing metrics of the first one, since it is the best result and the best result is always the one that is saved to disk. We can see recall (0.69) is higher than precision (0.46) and the F1-score is not to bad (0.55). However, we now need to inspect the terms that the model extracts.
We should also keep it mind we are fine-tuning and evaluating the model on an automatically annotated Wikipedia corpus, we should expect better results using better data.

#### Extraction
Once our model has been fine-tuned, we can run the extraction. The workflow is the same as the other two methodologies, although this time we will be using the `BertMethodology` class.
```python
from TBXTools import Extractor
from TBXTools.methodology import BertMethodology

methodology = BertMethodology(model="tutorial-model")

extractor = Extractor(
    project_name="wiki-bert-test",
    methodology=methodology,
    corpus=corpus.test,
    language="en",
)

results = extractor.extract()
```
Output:
```
Creating project: wiki-bert-test.sqlite
Loading data to database
Segments loaded
Stopwords loaded
Inner stopwords loaded

BertMethodology initialized
Running term extraction

Initializing model:  tutorial-model
Loading weights: 100%|██████████| 199/199 [00:00<00:00, 11115.10it/s]
Tokenizing segments: 100%|██████████| 1556/1556 [00:07<00:00, 209.24it/s]

Predicting terms
Term extraction finished
```

The extracted candidate terms are the following (filtered afterwards to only include n=2 and n=3, just like in previous methodologies):

```
bipolar disorder	2	count	40
mental illness	2	count	16
mental health	2	count	14
mental disorder	2	count	12
personality disorders	2	count	7
adverse effects	2	count	6
mental disorders	2	count	6
nervous system	2	count	5
alcohol use disorder	3	count	5
alcohol dependence	2	count	4
general population	2	count	4
antipsychotic drugs	2	count	4
alcohol misuse	2	count	3
substance abuse	2	count	3
depressive disorder	2	count	3
mental impairment	2	count	3
mental health services	3	count	2
mental health conditions	3	count	2
nursing homes	2	count	2
substance use disorders	3	count	2
borderline personality disorder	3	count	2
weight gain	2	count	2
```

Once the extraction process is complete, the resulting candidates are stored inside a `Results` object returned by the `extract()` method. On this `Results` object, we can execute several inspection and filtering methods, detailed in the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section. There are also two specific methods that can be used with this methodology: `evaluate()` and `false_positives()`. These methods are used to compare the predictions against an already annotated dataset.

<!-- ### Using an annotated corpus

wip -->

---

Next section: [Results](https://github.com/grial-research-group/TBXTools/wiki/Results)