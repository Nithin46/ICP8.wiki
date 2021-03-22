In this assignment, I have performed Triplet extraction on the 3 input files, and with the output of that, I have created Ontologies using the Protege tool.

First, I'm importing the libraries to perform Triplet Extraction.

`!pip install textacy,
import spacy,
import textacy`

Then I'm taking the Input from 3 different text files using File operations and finally storing it in a single variable called 'doc'. The O/p of this will be in a format of List but to perform the Split() operation, the data should be in the form of String. So, I'm converting the list data to String Data using Join().

![](https://github.com/Nithin46/ICP8/blob/main/Documents/1.png)

Then, I'm passing the converted String to NLP to perform Triplet analysis. And the code is mentioned below.

![](https://github.com/Nithin46/ICP8/blob/main/Documents/2.png)


With the Triplet output, I had created an Ontology in Protege tool.

Predicates (Relation between instances) - hasChild, hasGender, hasSibling, wouldOffer, hasParent

Subjects: Family, Gender, Father, Mother, Son, Daughter, Aunt, Cousins, grandParents, Uncle 

Objects: Predictability, Structure, Safety, Offer

The final Ontology diagram is mentioned below:

![](https://github.com/Nithin46/ICP8/blob/main/Documents/Ontology.png)
