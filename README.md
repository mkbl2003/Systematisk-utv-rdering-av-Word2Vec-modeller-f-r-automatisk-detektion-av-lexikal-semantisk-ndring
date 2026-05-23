# Systematic Examination of Word2Vec Models for Automatic Detection of Lexical Semantic Change
This repository contains all scripts and Word2Vec models that were used in my bachelor thesis work. For more details about my bachelor thesis, see _Kandidatuppsats_Marko(8).pdf_ (text only available in Swedish). 

## Requirements
To use the scripts and Word2Vec models, you will have to install _Gensim_ (Řehůřek &
Sojka, 2010), _AdjustText_ (Flyamer et al., 2024), _Matplotlib_  (Hunter, 2007), _NLTK_ (Bird et al., 2009) and _Numpy_ (Harris et al., 2020). 

## Usage
To train a Word2Vec model, use the following command: 
```bash
python3 train_word_vec.py "input_file.txt" "output_file.txt"
``` 
Change the filenames as needed. If you use unlemmatised data, make sure the string "token" is in the input filename, otherwise the code will not work.

To add a suffix to your targets, use the following commands in Python:
```python
import word_changer
word_changer.word_changer("file_with_targets.txt", "input_file.txt", "output_file.txt", suffix="_suffix")
```
Change the filenames as needed. Change "_suffix" to a suffix that best suits your purposes.

To generate the cosine method results for the models adjusted with word injection, use these commands in Python:
```python
import result_generator_composite
result_generator_composite.main('composite_model.model')
```
The commands above assign the first 12 targets that did not change meaning and the next 3 that did change meaning in the target list as training set and the rest as test set. If you want to use the last 15 targets as training set and the rest as test set, use the following commands instead:
```python
import result_generator_composite
result_generator_composite.main('composite_model.model', mode="last15")
```

To generate the top n list method results for the models adjusted with word injection, use these commands in Python:
```python
import result_generator_composite
result_generator_composite.main_top_n_list('composite_model.model', n=n)
```

The variable _n_ determines the top n words used in the top n list. Change n as needed. 

To generate the cosine method results for the models adjusted with Orthogonal Procrustes, use these commands in Python:
```python
import result_generator
result_generator_composite.main('model1.model', 'model2.model')
```

The optional parameter _mode_ and function _main_top_n_list_ work in the same way in _result_generator_ as in _result_generator_composite_.

To create a visualisation of the targets in the Word2Vec models, use the following commands in Python:
```python
import result_generator
result_generator.visualizer_tsne('model1.model', 'model2.model', targets='targets'
```

The _targets_ parameter determines which targets are visualized, where the default is to visualize all targets. Change the targets parameter to _tag_one_ or _tag_zero_ if you only want to visualize the targets with tag one or zero, i.e. the targets that did and did not change meaning, respectively. 

The function _visualizer_tsne_ is available in result_generator as well, and works the same way as in result_generator_composite.

## References
Bird, S., Klein, E., & Loper, E. (2010). _Natural language processing with Python: analyzing
text with the natural language toolkit_ (Online Ausg. [1., korr. Aufl.]). O’Reilly.

Flyamer, I., Xue, Z., Colin, Li, A., Neff, R., Vazquez, V., Dicks, S., Gustafsson, O., Morshed,
N., Espinoza, J. L., JasonMendoza2008, mski_iksm, Vaulin, N., Sandro, Edelbrock, S.,
scaine1, 136s & Lee, O. (2024). _Phlya/adjustText: 1.3.0_ (Version v1.3.0). Zenodo. https://doi.org/10.5281/zenodo.14019059

Harris, C. R., Millman, K. J., Van Der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau,
D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., Van
Kerkwijk, M. H., Brett, M., Haldane, A., Del Río, J. F., Wiebe, M., Peterson, P., …
Oliphant, T. E. (2020). Array programming with NumPy. _Nature_, 585(7825), 357–362.
https://doi.org/10.1038/s41586-020-2649-2

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. _Computing in Science & Engineering, 9_(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Řehůřek, R., & Sojka, P. (2010). Software Framework for Topic Modelling with Large Corpora.
_Proceedings of the LREC 2010 Workshop on New Challenges for NLP Frameworks_, 45–
50
