## Machine Learning and Marginalia in Early Modern English Print

Marginalia—notes and markings made by hand in the margins of a page—abound
in the millions of images of pages of print materials held in large-scale digital collections
and databases, however, to identify the presence of marginalia in digital print collec-
tions, researchers need to manually turn every page image. We need an handwritten
text recognition system (HTR) to automatically identify marginalia in large datasets
of print images. 

This paper presents a convolutional neural network (CNN) for the
detection of handwritten text in print. The network is trained on 202 images drawn
from books held in the University of California, Los Angeles’s (UCLA) Clark Library
and digitized for its online collection, Early Modern Annotated Books: a copy of the
fourth edition of John Milton’s poem, Paradise Lost (1698), a book of alchemy, Cheira-
gogia heliana (1659), and volume three in the anthology Poetry Longwaies (1683-1685)
annotated by the political diarist, Narcissus Luttrell (1657-1732). 

The network per-
forms to return the highest number of possible pages containing marginalia, with a 83
percent recall, while it is in need of improvement for accuracy and precision with rates
of 77 percent and 71 percent.
