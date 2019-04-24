# What is Existential Restriction:
Existential restrictions are the most common type of quantifying restriction find in OWL ontology. That means it’s really important to know it very clearly.As usual let's see what others say about existential restriction before doing something our own.I have one request, if you are board with reading first two sections (highly recommended) quickly jump into the last section where we are discussing our own example.

## What Others Say 
> An existential restriction describes the class of individuals that have at least one kind of relationship along a specified property to an individual that is a member of a specified class.
> restriction(hasFatContent someValuesFrom FatContent) 

Taken from “A Heuristic Approach to Explain the Inconsistency in OWL Ontologies Hai Wang, Matthew Horridge, Alan Rector, Nick Drummond, Julian Seidenberg” [Link](https://protege.stanford.edu/conference/2005/slides/5.3_Wang_protege11.pdf)

***

Don’t look at **Description Logic Syntax** in this point all of a sudden your hair may terns into gray 😆 


In the Practical Guide to Build OWL Ontologies Using Protégé 4 and CO – ODE Tool Edition 1.3 they have describe existential restriction as 
> An existential restriction describes a class of individuals that has **at least one** **(some)** relationship along a specified property to an individual that is a member of a specified class.

In their example they have mention 

> **hasBase** some **PizzaBase** describes all the individuals that have **at leat one** relationship along the **hasBase** property to an individual that is a member of the class **PizzaBase**

Luckyly they have add below sentence in their description ❤️ 
_In more natural English, **all of the individuals that have at least one pizza base**_ 

I know, if you are a beginner you may have a  little confusion because you do not have any idea about the class hierachy and object property hierachy of the pizza ontology.I am doing the Exercise 16 of the practicle guide and look at the two hierarchies I have created inside protégé 

1. [Class Hierarchy ](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Tutorial/01%20-%20Classhierachy.png)
1. [Object Hierarchy ](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Tutorial/02%20-%20Object%20Properties.PNG)
1. [Description of hasBase Property](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Tutorial/03%20-%20Description%20hasBase.PNG)

***
## Move into Ours 
If you are dealing with dbms (Entity Relationship) you may familiar with terms like  **at most one** and **at least one** 

Here** at least one** indicate** 1 or more **; simply we can call it as **“some”**
 
Okay, so far, we were just looking at what others say and their examples regarding the existential restriction. Let’s move on to our shoe ontology. Please remember this is the most important part of our discussions Here we are sorting each description and example we have discussed earlier.

In our ontology we need to implement the below logic (restriction)
_“For something to be a member of our class call **“AthleticShoe”** it needs **at least one** (in OWL they identify it as some) associated **heel** as component.”_

We can achieve this logic using existential restriction. In OWL we are specifying our restriction **along the property**. When we go through the logic statement, we can identify **“Heel”** is the _**filler class**_.

![](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Tutorial/04%20-%20What%20is%20Existential.PNG)

![](https://github.com/Nadeesha9090/Practice---Ontology/blob/master/GithubWiki/images/05%20-%20Tutorial/05%20-%20Extinsial%20Restriction.PNG)

Hope you have clearly understood what it means by Existential Restriction. I do this because I love blogging .I always encourage you to read and go through the contents in original documents because when you learn something clarity is the most important aspect; your speed is not a huge issue unless you have to reach a deadline 🤓 .
