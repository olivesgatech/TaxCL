# Taxes are all you need: Integration of Taxonomical Hierarchy Relationships into the Contrastive Loss
***

This work was done in the [Omni Lab for Intelligent Visual Engineering and Science (OLIVES) @ Georgia Tech](https://ghassanalregib.info/). 
It has recently been accepted as a paper at the IEEE International Conference on Image Processing 2024 !!
Feel free to check our lab's [Website](https://alregib.ece.gatech.edu/) 
and [GitHub](https://github.com/olivesgatech) for other interesting work!!!

***

## Abstract
In this work, we propose a novel supervised contrastive loss
that enables the integration of taxonomic hierarchy informa-
tion during the representation learning process. A supervised
contrastive loss operates by enforcing that images with the
same class label (positive samples) project closer to each
other than images with differing class labels (negative sam-
ples). The advantage of this approach is that it directly
penalizes the structure of the representation space itself. This
enables greater flexibility with respect to encoding semantic
concepts. However, the standard supervised contrastive loss
only enforces semantic structure based on the downstream
task (i.e. the class label). In reality, the class label is only
one level of a hierarchy of different semantic relationships
known as a taxonomy. For example, the class label is often-
times the species of an animal, but between different classes
there are higher order relationships such as all animals with
wings being “birds”. We show that by explicitly accounting
for these relationships with a weighting penalty in the con-
trastive loss we can out-perform the supervised contrastive
loss. Additionally, we demonstrate the adaptability of the
notion of a taxonomy by integrating our loss into medical and
noise-based settings that show performance improvements by
as much as 7%.


## Visual Abstract
Our method is motivated by the idea that datasets exhibit a natural hierarchical structure:
![Concept](./visuals/tax_structure.jpg).

Therefore, supervised representation algorithms should be able to make use of available superclass or hierarchy information to guide the representation learning process.
![Method](./visuals/methodology.jpg)

## Data
This code is dataset agnostic. However, in order to make use of this repo the dataset must be organized in a hierarchical manner to suit the use cases of your specific application domain. We show an example in this repo with the superclass structure of Cifar-100. However, alterations for different use cases are required.


## Code Usage
0. Set up an appropriate environment based on the structtions of the solo-learn codebase.
1. Go to scripts/pretrain/cifar/simclr_superclass.yaml
2. Modify the script to have the parameters of interest for your experiment.
3. Within this script, there is a field where you can specify the "method" and its "type"
4. Type can be set to superclass for using the TaxCL method or any other field for comparisons.
5. On the command line you can initiate training of the backbone with:
```
python3 main_pretrain.py scripts/pretrain/dataset_of_interest script.yaml
```
6. All other functionalities are the same as in the solo-learn codebase.




## Citation

```bibtex
@article{ICIP2024,
  author  = {Kiran Kokilepersaud and Yavuz Yarici and Mohit Prabhushankar and Ghassan AlRegib},
  title   = {TAXES ARE ALL YOU NEED: INTEGRATION OF TAXONOMICAL HIERARCHY
RELATIONSHIPS INTO THE CONTRASTIVE LOSS},
  journal = {International Conference on Image Processing (ICIP)},
  year    = {2024},
  url     = {https://arxiv.org/abs/2406.06848}
}
```
## Links

**Assiociated Website**: https://alregib.ece.gatech.edu/

**Code Acknowledgement**: Code draws partially from the following codebase(s):

* https://github.com/vturrisi/solo-learn
