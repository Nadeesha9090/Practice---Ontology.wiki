Throughout this discussion I am trying to provide effective examples for seven types of properties which belongs to OWL object Property Characterization.
1. Functional Properties
1. Inverse Functional Properties 
1. Transitive Properties
1. Symmetric Properties
1. Asymmetric Properties
1. Reflexive Properties
1. Irreflexive Properties 

## Functional Properties 
Here for the subjectA has a pass boundary which is defined as **C Grade** and **C Grade** is equivalent to **45 Marks** .So both **C Grade and 45 Marks refers to the same individual**.
![Functional Properties](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/1%20-%20Functional%20Properties%20-%20M.PNG)


## Inverse Functional Properties
If you look at the above functional property it says **"hasPassBoundary"** and here the inverse of the above relationship is **"isPassBoundaryOf"**

![Inverse Functional Properties](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/2%20-%20Inverse%20Functional%20Properties%20-%20M.PNG)


## Transitive Properties
If you have done DBMS you may heard of Transitive Dependencies. Where A relates to B and B relates to C ; A relates to C. Similar scenario is applicable here.
![Transitive Properties](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/03%20-%20Transtive%20Dependency%20-%20M2.PNG)

## Symmetric Properties
Here Ann is relates to John through **"hasPartner"** property and this property is true bidirectionally.Similar scenario can be seen with the **"hasSibling"** property too.
![Symmetric Properties ](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/04%20-%20Symetric%20Properties%20-%20M.PNG)

## Asymmetric Properties
If a property is asymmetric we cannot use it in the other way around. For and example if A **"isFatherOF"** B cannot use in the other way around.Simply if A is the father and B is the Son.We cannot say B is the father of A.
![Asymmetric Properties](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Asymetric%20Properties%20-%20M.PNG)

## Reflexive Properties
This property implies the relationship to itself.Here **45 marks** equals to **C grade** and similarly **45 marks equals to 45 marks itself**.
![Reflexive Properties ](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/06%20-%20Reflexive%20properties%20-%20M'.PNG)

## Irreflexive Properties
Even though Insert Card precedes to withdraw money;  **never insert cart precedes to insert card itself**.
![Irreflexive Properties](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/07%20-%20Irreflexive%20Poperties%20-%20M.PNG)

I have created these examples by using my self study knowledge outcomes and if you have any doubt regarding above given examples highly recommend to read "A Practical Guide to Building OWL Ontologies  using Protege Tools" by Matthew Horridge; it consist with nice examples and explanations👋 