The `datasets` module implemented in the tool supports functions to load human-annotated datasets for ATE to quickly evaluate the implementation of, specially, BERT-based models. These datasets are packaged with the tool in JSONL, and are loaded using `pandas`. These datasets are ready to be used with the tool for training, validating, and evaluating (specially) BERT-based models, although they might prove useful to test other methodologies and postprocessing methods.

Each dataset contains three attributes:

- `df`: contains a `pandas` dataframe.
- `golden_labels`: contains the annotated terms of each segment in the corpus.
- `corpus`: contains the segmented corpus.

The split can be accessed by passing either `"test"` or `"train"` to the `split` argument of the load function. Currenly, only the [DETECH26](https://github.com/gmdn/DETECH2026) dataset is available, it can be loaded with the function `load_detech26()`.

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