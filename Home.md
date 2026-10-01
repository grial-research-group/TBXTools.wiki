# What is `TBXTools`? 

`TBXTools` is a free and open-source Python library for automatic terminology extraction (ATE). It supports techniques and algorithms for the detection of terms in corpora, using traditional methodologies such as statistical or linguistic, as well as a more recent methodology based on BERT (Bidirectional encoder representations from transformers).

It supports monolingual automatic terminology extraction using three different methodologies:

- Statistical
- Linguistic
- BERT-based

For a quick introduction to the tool, you may check [Getting started](https://github.com/grial-research-group/TBXTools/wiki/Getting-started). For an in-depth tutorial, you may check our [Tutorial](https://github.com/grial-research-group/TBXTools/wiki/Tutorial).

# How to cite `TBXTools`?

If you use the tool in your research feel free to cite it:

- To reference the tool in general, or if you use the statistical or linguistic methodologies, you may cite the original article [TBXTools: A Free, Fast and Flexible Tool for Automatic Terminology Extraction](https://aclanthology.org/R15-1062/):

```bibtex
@inproceedings{oliver-vazquez-2015-tbxtools,
    title = "{TBXT}ools: A Free, Fast and Flexible Tool for Automatic Terminology Extraction",
    author = "Oliver, Antoni  and
      V{\`a}zquez, Merc{\`e}",
    editor = "Mitkov, Ruslan  and
      Angelova, Galia  and
      Bontcheva, Kalina",
    booktitle = "Proceedings of the International Conference Recent Advances in Natural Language Processing",
    month = sep,
    year = "2015",
    address = "Hissar, Bulgaria",
    publisher = "INCOMA Ltd. Shoumen, BULGARIA",
    url = "https://aclanthology.org/R15-1062/",
    pages = "473--479"
}
```

- If you use the Token Slot Recognition (TSR) filter, you may cite [TermEval 2020: Using TSR Filtering Method to Improve Automatic Term Extraction](https://aclanthology.org/2020.computerm-1.15/):

```bibtex
@inproceedings{oliver-vazquez-2020-termeval,
    title = "{T}erm{E}val 2020: Using {TSR} Filtering Method to Improve Automatic Term Extraction",
    author = "Oliver, Antoni  and
      V{\`a}zquez, Merc{\`e}",
    editor = "Daille, B{\'e}atrice  and
      Kageura, Kyo  and
      Terryn, Ayla Rigouts",
    booktitle = "Proceedings of the 6th International Workshop on Computational Terminology",
    month = may,
    year = "2020",
    address = "Marseille, France",
    publisher = "European Language Resources Association",
    url = "https://aclanthology.org/2020.computerm-1.15/",
    pages = "106--113",
    language = "eng",
    ISBN = "979-10-95546-57-3"
}
```

- If you use the BERT methodology, you may cite [Adapting TBXTools to automatic terminology extraction with BERT](https://ceur-ws.org/Vol-4215/paper1.pdf):

```bibtex
@inproceedings{lopez2026adapting,
  title = {Adapting {{TBXTools}} to Automatic Terminology Extraction with {{BERT}}},
  booktitle = {Proceedings of the {{DEfinition}} and {{Term Extraction CHallenge}} ({{DETECH}} 2026)},
  author = {{L{\'o}pez-S{\'a}nchez}, Gonzalo and 
    {Morales-Hurtado}, Patricia and 
    V{\'a}zquez, Merc{\`e} and 
    {Morales-Moreno}, Albert and 
    Rodr{\'i}guez V{\'a}zquez, Silvia},
  year = {2026},
  volume = {4215},
  publisher = {CEUR Workshop Proceedings},
  address = {Zadar, Croacia},
  issn = {1613-0073},
  url = {https://ceur-ws.org/Vol-4215/paper1.pdf}
}
```
