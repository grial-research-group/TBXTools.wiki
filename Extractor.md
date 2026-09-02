`Extractor` is the main class users interact with and needs to be imported directly from the root package.

```python
from TBXTools import Extractor
```

It needs to be initialized with at least four arguments:

- `project_name`: the name of the database where everything will be saved.
    - A SQLite database is implemented primarily to be able to work with big corpora. This is also useful because, once the extraction has been done, the results (among other things) are saved to the database. This allows users to easily recover results from past extractions without having to run them again. Projects can also be easily shared just by sharing the .sqlite file.
- `methodology`: this argument takes a `Methodology` object, i.e., statistical, linguistic or BERT-based. This is explained in detail in the [Methodology](https://github.com/gon-zalo/TBXTools/wiki/Methodology) section.
- `corpus`: the text corpus used as the source for terminology extraction. A list of corpora can also be passed, e.g. `corpora = ["corpus1.txt", "corpus2.txt"]`.
- `language`: the language of the corpus. This argument accepts language names (`English`, `Catalan`) or ISO codes (`en`, `eng`, `ca`, `cat`).

```python
from TBXTools import Extractor

extractor = Extractor(
    project_name="wiki",
    methodology="", # mandatory, but we are ommiting it in this snippet
    corpus="wikipedia-mental-health.txt",
    language="en"
)
```

The class also accepts some additional optional arguments:
- `stopwords`: the tool imports by default a list of stopwords, in the language passed in the `language` argument, from `spaCy`. However, if the chosen language is not supported by this library (check language support [here](https://spacy.io/usage/models/#languages)), you will need to use your own list of stopwords . 
    - If you wish to use your own list anyway, you can also pass your own list. This argument accepts a text file with a stopword in each line.
- `inner_stopwords`: the tool comes with a list of inner stopwords, i.e., stopwords that appear inside multi-word terms, for only four languages: Catalan, Spanish, English, and French. If you have a list of inner stopwords, you can pass it to the argument. It accepts a text file with an inner stopword in each line.
- `overwrite_project`: if `False`, it fetches the results from the database, if it exists and it contains extraction results. This configuration allows for easy recovery of past extractions, without the need to run them again. However, if you wish to change the configuration in the `Extractor` or in the `Methodology` objects and maintain the same project name, it should be set to `True`. It is `False` by default.

The available methods of the class are:
- `add_stopwords()`: updates the list of stopwords in the project. It accepts a list of strings and adds each one to the list of stopwords to be used by the tool. This is useful to filter out specific words from specialized corpora.
- `add_inner_stopwords()`: updates the list of inner stopwords in the project. It works like the previous method.
- `extract()`: runs the automatic terminology extraction process. This is the main method of the class. It returns a `Results` object that can be interacted with for inspecting, and postprocessing of candidate terms. You can read more about it in the [Results](https://github.com/gon-zalo/TBXTools/wiki/Results) section.

```python
extractor.add_stopwords(["approximately"])

results = extractor.extract()
```

---

Next section: [Methodology](https://github.com/gon-zalo/TBXTools/wiki/Methodology)