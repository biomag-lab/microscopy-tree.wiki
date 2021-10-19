We collected some challenging cases where nucleus segmentation might hit an obstacle. These are shown in the info panel of the [tree](https://biomag-lab.github.io/microscopy-tree/) with representative example images. The following cases are considered so far:

- [elongated](#elongated)
- [concave](#concave)
- [deviating](#deviating)
- [wobbling](#wobbling)
- [heterogen](#heterogeneous)
- [fragmented](#fragmented)
- [overlapping](#overlapping)

Notably, when included in the training data for a DNN/CNN, most of these challenges can be addressed.

### Typical nucleus
Found on most microscopy image recordings of cell or tissue samples, nuclei are overwhelmingly round, circular (convex) objects as far as morphology is concerned. Their texture depends on the microscope type and label, generally they have homogeneous intensity over the extent of the object (except e.g. when the cell cycle is in some of the mitotic phases with condensed chromatin), the size and shape does not vary significantly in the sample for the same cell type.
In case of mixed cell cultures (co-cultures) or a tissue section containing various cell types, cell heterogeneity occurs, thus nuclei may have varying visual properties.

### Elongated
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_elongated.png|alt=elongated]]

Related to the shape of the nucleus.
Typically found in e.g. smooth muscle cells, the extent of the nucleus is far larger in one axis (major axis) compared to the other (minor axis) resulting in a longer, less round object whose major axis length >> minor axis length. CNNs trained only on [conventional nucleus shapes](#typical-nucleus) often **split** these objects to multiple smaller, more round fragments. 

### Concave
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_concave.png|alt=concave]]

Related to the shape of the nucleus.
When the shape of the object is not convex. Segmentation methods might **split** such an object by the concave angle(s) into multiple parts. Methods that rely on shape descriptors or such object segmentation CNNs that have been trained on representative examples can eliminate this issue.

### Deviating
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_deviating.png|alt=deviating]]

Related to the shape and intensity/texture of the nucleus.
Induced by e.g. experimental conditions, abruption in the normal cell cycle or apoptosis, the cell undergoes structural changes visible on microscopy images as an irregular shape (outline) of the nucleus as well as intensity profile changes from the other (normal) cells, optionally with a change in texture (e.g. highlighted aggregations). The various shapes might not be easily recognised by CNNs unless trained for such data, while classical image processing methods might fail to detect the irregular intensity/texture of these nuclei when parameterized for the normal appearance of the given sample.

### Wobbling
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_wobbling.png|alt=wobbling]]

Related to the shape of the nucleus.
Similar to [deviating](#deviating), but rather focused on the morphological point of view.

### Heterogeneous
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_heterogen.png|alt=heterogen]]

Related to the shape and intensity/texture of the nucleus.
When multiple types of cells are present in the sample (co-culture or tissue section), cell heterogeneity is visible. Thus, nuclei of different shapes, sizes, staining intesities and patterns are detectable. When cluttered (clumped), especially in over-confluent cell cultures of e.g. cancer cells, the separation of individual objects is difficult for most methods resulting in **merges**.

### Fragmented
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_fragmented.png|alt=fragmented]]

Related to the intensity/texture of the nucleus.
Fragmented intensities may be visible inside the nuclear boundaries due to e.g. experimental conditions. When using confocal microscopy, these are more prominent.

### Overlapping
[[https://github.com/biomag-lab/microscopy-tree/blob/main/data/images/challenge_overlapping.png|alt=overlapping]]

Related to the shape and intensity/texture of the nucleus.
Often appearing in over-confluent cell cultures (as for the nuclei) and generally in cell cultures (as for the cytoplasms which are not our primary concern here), when an image region corresponds to multiple nuclei at the same time. In case of fluorescent labels, overlapping regions appear to show increased intensity.