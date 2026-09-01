The `extract()` method generates a `Results` object. This object stores all the extracted candidates and serves us as our primary interface to interact with the extracted data. On this `Results` object, we can execute several inspection and filtering methods.

# Inspecting the data


## Visualize a summary of the data:

The method `summary()`


## Visualize the top candidate terms


The method `print_candidates()` displays in the terminal a formatted list of the top extracted candidate terms.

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

# Postprocessing candidate terms

So far we have covered the basic procedure for term extraction. However, several postprocessing strategies can be implemented to refine candidate quality. These filtering strategies include:
`regex_exclusion`, `nest_normalization`, `lemmatization` and `tsr`. These filtering methods are applied directly to the `Results` object. 

Applying these strategies is entirely optional, depending on your specific needs and data. You can choose to skip postprocessing altogether, apply all strategies, or selectively run only a subset of them. However, whenever multiple filters are applied, **users need to give serious thought to the execution order of these methods**. Given that each method directly modifies the internal state of the `Results` object, executing them in a different sequence can alter term counts or eliminate candidates prematurely.

## Regular expressions exclusion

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

## Nested frequency normalization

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

## Lemmatization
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

## Token Slot Recognition (TSR)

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
[DEBUG] Extracting components from 15 reference tsr_terms...

[DEBUG] Initial TSR Vocabulary:
  • First (15): ['bipolar', 'control', 'health', 'major', 'mental', 'mood', 'neurodevelopmental', 'psychiatric', 'psychotic', 'risk', 'sleep', 'substance']
  • Middle (2): ['health']
  • Last (10): ['apnea', 'depression', 'diagnosis', 'disorder', 'factor', 'problem', 'professional', 'service', 'use']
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

### Flexible Filtering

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

        [ACCEPTED]  Candidate: 'mental disorders'
                    Match Detail: 
                    FIRST: 'mental' [OK] 
                    LAST: 'disorders' [FAIL]
        
        [REJECTED]  Candidate: 'university press'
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

### Strict Filtering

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

### Combined Filtering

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

## Declension normalization
.

## Saving candidate terms to disk

The method `save_candidates()` allows saving the candidate terms to disk.

**Parameters**

- `path`: path of the file to be saved. An extension can be passed to this argument to choose one of the supported ones: CSV, TXT, XLSX and JSONL. Defaults to .txt if no extension is detected.
- `only_candidates`: exports only candidate terms, without n, and frequency,
- `by`: exports the data by segment or segment id by passing  `"segment"` or `"id"` respectively. If `"segment"`, data is exported containing segment id, segment, and candidate terms extracted from it. If `"id"`, the segment is omitted. Useful to inspect in detail which segments contain which terms.
- `explode`: exports each candidate term in its own row, replicating id and/or segment accordingly. Only works if `by` is being used.

By default, candidate terms are saved in a tabular format, containing four columns: candidate, n, measure, and value.
```python
results.save_candidates("candidates")
```

If no arguments are passed, the file looks like this by default (we are only showing the top 20 candidate terms, in reality all extracted terms are exported):

```
candidate	n	measure	value
bipolar disorder	2	frequency	270
mental health	2	frequency	144
united states	2	frequency	140
mental disorders	2	frequency	118
new york	2	frequency	107
mental illness	2	frequency	103
golden rule	2	frequency	83
mental disorder	2	frequency	76
major depressive	2	frequency	64
alcohol use	2	frequency	63
nervous system	2	frequency	54
depressive disorder	2	frequency	54
people with bipolar	3	frequency	48
major depression	2	frequency	43
jacques lacan	2	frequency	40
major depressive disorder	3	frequency	40
bipolar i disorder	3	frequency	40
insanity defense	2	frequency	38
wernicke's aphasia	2	frequency	37
```

If we want to inspect in detail the segments, we may use the `by` argument. We will also save it to JSONL:
```python
results.save_candidates(path="candidates.jsonl", by="segment")
```
The first five segments of the file look like this:
```
{"id":0,"segment":"In some cases such behaviors are hypothesized to be equivalent to symptoms associated with psychiatric disorders in humans such as depression, anxiety disorders, eating disorders and post-traumatic stress disorder.","candidates":["psychiatric disorders","anxiety disorder","stress disorder","post-traumatic stress","post-traumatic stress disorder","anxiety disorders","eating disorders","symptoms associated","psychiatric disorder","associated with psychiatric","eating disorder"]}
{"id":1,"segment":"In fact, catatonia was a subtype of schizophrenia as recently as the DSM-III, and was not revised to be able to be applied to mood disorders until 1994 with the release of the DSM-IV.","candidates":["mood disorders","mood disorder"]}
{"id":3,"segment":"+Wernicke's Aphasia Symptom ChecklistSymptomPatients with Wernicke's AphasiaComprehension of spoken materialImpaired (can range from mild to severe)Segmental phonologyImpaired (phonemic paraphasia, neologisms, jargon)Word selectionImpaired (semantic paraphasia, empty speech)Word semanticsNormalFluency (production of speech)Normal or overly fluent (logorrhea)Production of writingNormalUse of function wordsNormalGrammaticalityNormal or mildly impaired (paragrammatism)Repetition of what others sayImpairedControversial proficiencyNormalConcern about impairmentLittle to noneConcern about errors in languageLittle to noneShort-term retention and recall of verbal materialsImpaired","candidates":["range from mild","phonemic paraphasia"]}
{"id":5,"segment":"The anterior region of Broca's area is involved in semantic processing, while the posterior region involves phonological processing (Bohsali, 2015).","candidates":["semantic processing","phonological processing"]}
{"id":10,"segment":"Alcohol is addictive, and heavy long-term use results in many negative health and social consequences.","candidates":["long-term use","heavy long-term","heavy long-term use"]}
```
If we do not want to include the segments, we may just export the segment ID:

```python
results.save_candidates(path="candidates.csv", by="id", explode=True)
```
The resulting file looks like this (we are only showing the candidate terms extracted from the first segment):
```
id,candidates
0,psychiatric disorders
0,anxiety disorder
0,stress disorder
0,post-traumatic stress
0,post-traumatic stress disorder
0,anxiety disorders
0,eating disorders
0,symptoms associated
0,psychiatric disorder
0,associated with psychiatric
0,eating disorder
```