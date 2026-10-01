`TBXTools` is designed for simplicity and is centered around two primary Python classes: an `Extractor` class and a `Methodology` class. Users need to initialize and configure both objects. Once that is done, the term extraction can be run using `extract()`. What follows is a short guide that illustrates the basic functionality of the tool. For a more in-depth guide that showcases everything in much more detail, please refer to the [Tutorial]([Results](https://github.com/grial-research-group/TBXTools/wiki/Tutorial)).

# Extracting candidate terms

To use the tool, you need at least two components: 

- `Extractor`: the main class you interact with.
- `Methodology`: a configuration object for your specific extraction method. Currently, three different methodologies are supported: statistical (`StatisticalMethodology`), linguistic (`LinguisticMethodology`), and BERT-based (`BertMethodology`).

You can import the `Extractor` directly from the root package, and your chosen `Methodology` from the methodologies module.

 The simplest workflow takes just a few lines of code. In this example, we will use the statistical methodology to extract terms from an English mental health corpus compiled from Wikipedia:

```python
from TBXTools import Extractor
from TBXTools.methodology import StatisticalMethodology

methodology = StatisticalMethodology(nmin=2, nmax=3, case_normalization=True) 
# nmin and nmax set the minimum and maximum length of the word n-grams respectively
# case_normalization lower cases everything and adjusts frequencies accordingly
extractor = Extractor(
  methodology=methodology,
  project_name="wiki",
  corpus="wikipedia-mental-health.txt",
  language="en" # accepts ISO codes ('en', 'eng') and language names ('english')
)
results = extractor.extract()
```

This will produce the following output in your terminal:

```
Creating project: wiki.sqlite
Loading data to database
Corpus loaded
Stopwords loaded
Inner stopwords loaded

StatisticalMethodology initialized
Running term extraction
Applying case normalization
```

The `results` object contains the extracted candidate terms. To quickly inspect the output, you can use the `print_candidates()` method, which displays the 20 most frequent terms by default, although a longer list can be displayed by passing an integer to the `limit` argument:

```python
results.print_candidates()
```
Output:
```
Top 20 candidate terms:
bipolar disorder
mental health
united states
mental disorders
new york
mental illness
golden rule
mental disorder
major depressive
alcohol use
nervous system
depressive disorder
people with bipolar
major depression
jacques lacan
major depressive disorder
bipolar i disorder
insanity defense
wernicke's aphasia
university press
```

The method `summary()` (work in progress) prints out a detailed summary of the extraction (top candidates by n-gram, corpus length, total extracted terms, statistical measures, etc.):

```python
results.summary()
```
Output:
```
------------------------- SUMMARY --------------------------
Segments in corpus: 10375
Candidate terms: 6415
------------------------------------------------------------
2-GRAMS  |  Total: 4652
  bipolar disorder, mental health, united states, mental
  disorders, new york, mental illness, golden rule, mental
  disorder, major depressive, alcohol use

3-GRAMS  |  Total: 1763
  people with bipolar, major depressive disorder, bipolar i
  disorder, manual of mental, alcohol use disorder, american
  psychiatric association, people with aphasia, world health
  organization, risk of suicide, cognitive behavioral
  therapy
```

# Postprocessing candidate terms
To improve our list candidate terms, we can make use of postprocessing methods such as:

- `regex_exclusion()`: Removes candidate terms that match strings or regular expressions.
- `nest_normalization()`: Normalizes candidate term frequencies by accounting for nested subterms. It reduces the frequency of terms that appear inside longer candidate terms.

> For more information about other postprocessing methods, you may take a look at the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section in the Tutorial.

## Regex exclusion
Let's filter out some unwanted **bigram** candidates with the first method. Before that, let's inspect the top **bigrams** and their frequencies. We can do this by setting `n=2` and `verbose=True`:

```python
results.print_candidates(n=2, verbose=True)
```
Output:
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

With a few very simple strings we can remove certain candidates. We will be using `mode="flexible"` for this. This mode allows the filtering of candidates without having to use complex regular expressions. For instance, `lacan` or `york` will remove any candidate that contains those words, like *jacques lacan*, *new york city*, or *new york times*. On the other hand, for `mode="strict"` you would need to write regexes that match the length of the candidates you want to filter out, e.g., to remove both *new york times* and *new york city* you would need a regular expression like `new york \w+`.

```python
regexes = ["york", "united states", "lacan", "et al"]
results.regex_exclusion(regexes, mode="flexible")
results.print_candidates(n=2, verbose=True)
```

Output:
```
Exclusion regexes loaded
Applying regex exclusion: 100%|█████████████████████████████████████████████████| 6415/6415 [00:00<00:00, 883888.84it/s]
Excluded 126 terms

Top 20 candidate terms (n = 2):
term, n, frequency
bipolar disorder, 2, 270
mental health, 2, 144
mental disorders, 2, 118
mental illness, 2, 103
golden rule, 2, 83
mental disorder, 2, 76
major depressive, 2, 64
alcohol use, 2, 63
nervous system, 2, 54
depressive disorder, 2, 54
major depression, 2, 43
insanity defense, 2, 38
wernicke's aphasia, 2, 37
university press, 2, 37
alcoholics anonymous, 2, 36
depressive episodes, 2, 36
alcohol dependence, 2, 36
use disorder, 2, 33
adverse effects, 2, 33
atypical antipsychotics, 2, 32
```

>Note that `regex_exclusion()` allows the use of any type of regular expression, not just simple strings. Regular expressions are very flexible and powerful. You can read more about the behaviour of this method and its modes in the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section in the [Tutorial](https://github.com/grial-research-group/TBXTools/wiki/Tutorial).

## Nested frequency normalization
Now lets try the second method. Again, before that let's take a look at the top **trigrams** now, this time at the top 10 only by setting `limit=10`:

```python
results.print_candidates(limit=10, n=3, verbose=True)
```
Output:
```
Top 10 candidate terms (n = 3):
term, n, frequency
people with bipolar, 3, 48
major depressive disorder, 3, 40
bipolar i disorder, 3, 40
manual of mental, 3, 25
alcohol use disorder, 3, 20
american psychiatric association, 3, 19
people with aphasia, 3, 17
world health organization, 3, 16
risk of suicide, 3, 15
cognitive behavioral therapy, 3, 15
```

The list of **bigrams** shown earlier in the previous section contained the candidates *major depressive* and *depressive disorder* and now we can see the **trigrams** list contains *major depressive disorder*. That is, both **bigrams** appear inside the **trigram**. By using `nest_normalization()` the frequency of the shorter terms will be reduced. We will also set a `percent` of 40.

```python
results.nest_normalization(percent=40)
results.print_candidates(limit=10, verbose=True, n=2)
results.print_candidates(limit=10, verbose=True, n=3)
```

Output:
```
Applying nested frequency normalization: 100%|████████████████████████████████████| 6289/6289 [00:02<00:00, 2976.09it/s]

Top 10 candidate terms (n = 2):
term, n, frequency
bipolar disorder, 2, 270
mental health, 2, 144
mental disorders, 2, 118
mental illness, 2, 103
golden rule, 2, 83
mental disorder, 2, 76
alcohol use, 2, 63
nervous system, 2, 54
major depression, 2, 43
insanity defense, 2, 38

Top 10 candidate terms (n = 3):
term, n, frequency
people with bipolar, 3, 48
major depressive disorder, 3, 40
bipolar i disorder, 3, 40
manual of mental, 3, 25
alcohol use disorder, 3, 20
american psychiatric association, 3, 19
people with aphasia, 3, 17
world health organization, 3, 16
risk of suicide, 3, 15
cognitive behavioral therapy, 3, 15
```
We can see both *depressive disorder* and *major depressive* disappeared from the top 10 bigrams, since their saw their respective frequencies reduced.

>For more information about the behaviour of `nest_normalization()` and the argument `percent` you can read the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section in the [Tutorial](https://github.com/grial-research-group/TBXTools/wiki/Tutorial).

# Saving candidate terms

Once we have finished postprocessing, we may save the list of candidates to disk using `results.save_candidates("mental-health-terms.csv")`. This method supports four formats (CSV, TXT, XLSX and JSONL) and exports the whole list of terms alongside `n` and their frequency. The following table is an example of the top 20 candidates:

|candidate|n|measure|value|
|---|---|---|---|
|bipolar disorder|2|frequency|270|
|mental health|2|frequency|144|
|mental disorders|2|frequency|118|
|mental illness|2|frequency|103|
|golden rule|2|frequency|83|
|mental disorder|2|frequency|76|
|alcohol use|2|frequency|63|
|nervous system|2|frequency|54|
|people with bipolar|3|frequency|48|
|major depression|2|frequency|43|
|major depressive disorder|3|frequency|40|
|bipolar i disorder|3|frequency|40|
|insanity defense|2|frequency|38|
|wernicke's aphasia|2|frequency|37|
|university press|2|frequency|37|
|alcoholics anonymous|2|frequency|36|
|depressive episodes|2|frequency|36|
|alcohol dependence|2|frequency|36|
|adverse effects|2|frequency|33|

> Results can be saved in multiple configurations. For more information, check the [Results](https://github.com/grial-research-group/TBXTools/wiki/Results) section in the [Tutorial](https://github.com/grial-research-group/TBXTools/wiki/Tutorial).