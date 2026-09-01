This tutorial showcases in detail all the functionalities implemented in `TBXTools`. For a short introduction you can check [2. Getting started](https://github.com/gon-zalo/TBXTools/wiki/2.-Getting-started).

The tutorial is primarily divided in three sections, each for one of the classes that users need to interact with:

1. [Extractor](https://github.com/gon-zalo/TBXTools/wiki/Extractor)
2. [Methodology](https://github.com/gon-zalo/TBXTools/wiki/Methodology)
3. [Results](https://github.com/gon-zalo/TBXTools/wiki/Results)
4. [Datasets](https://github.com/gon-zalo/TBXTools/wiki/Datasets)

The `Extractor` and `Methodology` classes go hand in hand, whereas `Results` handles the postprocessing of candidate terms once the extraction has been executed.

`Extractor` is the main class users interact with and needs to be imported directly from the root package. A `Methodology` object needs to be imported from the `methodology` module and passed to the `Extractor`. Currently, `TBXTools` supports the following methodologies: statistical (`StatisticalMethodology`), linguistic (`LinguisticMethodology`), and BERT-based (`BertMethodology`).

> **Data**
>  
> To ensure full reproducibility, all code snippets, frequency counts, and step-by-step postprocessing output logs shown throughout this tutorial are generated using a a mental health corpus compiled from the Wikipedia [Mental health](https://en.wikipedia.org/wiki/Category:Mental_health) category, and a external list of terms compiled from [IATE](https://iate.europa.eu/home), from the *health* domain.
>
> If you wish to replicate the exact results step-by-step, or take a detailed look into the data, you can download it directly from our repository:
> * **Sample corpus**: [`wikipedia-mental-health.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wikipedia-mental-health.txt)
> * **Reference terms**: [`iate-terms-medicine-en.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wiki-terms-medicine-en.txt)
> * **TSR terms**: [`tsr-terms.txt`](https://github.com/gon-zalo/TBXTools/tutorial/wiki-tsr-terms.txt)