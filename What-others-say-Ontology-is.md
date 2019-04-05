# Getting Started with Ontology 
I have created this repository to learn and practice ontology for myself.When I heard the term "Ontology" for the first time it was quite strange word for me. Initially I thought it was  kind of a **Philosophical** term.Usually when I find something new to learn I feel like a surveyor until I have a clear clarity on what I need to learn.It is only three moths period where I have start my journey with the term "Ontology";  as a 1990's kid I type "**What is Ontology ?**" query in google search engine 😆 .Let's see what I have found there.

## What is an Ontology 
[Wikipedia](https://en.wikipedia.org/wiki/Ontology_(information_science)) says : 
"In computer science and information science, an ontology encompasses a representation, formal naming, and definition of the categories, properties, and relations between the concepts, data, and entities that substantiate one, many, or all domains". 

## What is the difference between Object Oriented Modeling and Ontology 
I am an OOP guy, simply an Object Oriented Programming enthusiast; if you are a person who has done a computer science degree definitely you may feel the same way.So when I read through above quote I feel that can I relate this into Object Oriented Programming or is it a mix of OOP and Database .I quickly surf "**Can I relate ontology into Object Oriented Programming ?**".Once I do that I have found a nice article [Ontology Development 101: A Guide to Creating Your First Ontology](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html)

> _"Some ontology-design ideas in this guide originated from the literature on object-oriented design (Rumbaugh et al. 1991; Booch et al. 1997). However, ontology development is different from designing classes and relations in object-oriented programming. Object-oriented programming centers primarily around methods on classes—a programmer makes design decisions based on the **operational properties of a class**, whereas an ontology designer makes these decisions based on the **structural properties of a class**. As a result, a class structure and relations among classes in an ontology are different from the structure for a similar domain in an object-oriented program."_

To continue this reading you must have a clear clarity on what is the difference between Structural Properties of a Class and Operational Properties of a Class.Structural properties focus on the static features of the object of the class (attributes) and operational properties focus on the behavioral features (dynamic features) of a class.When it came to this point I cannot satisfy with above conclusion. When I was digging down into this difference I have found a nice research paper [Ontologies and Object models in Object Oriented Software Engineering](http://www.iaeng.org/IJCS/issues_v33/issue_1/IJCS_33_1_4.pdf)

In the conclusion part of the above research paper it says "Ontology is different from object-oriented modeling (represented in UML) in several ways those are:

> 1. The most profound difference is that the ontology technology is theoretically found on logic. While **ontology allows automated reasoning or inference**, object-oriented modeling does not.

> 1. Another difference is the treatment of properties; while the** ontology technology treats properties as the firstclass citizen**, the object-oriented modeling does not. That is,while the **ontology technology allows inheritance of properties**, the object oriented modeling does not.

> 1. While the ontology technology allows arbitrary user-defined relationships among classes (a type property), the objectoriented modeling limits the relationship types to the subclass-superclass hierarchical relationship. While the ontology technology allows adding properties to relationships such as symmetry, transitivity, and inversion so that they are used in reasoning, the object-oriented modeling does not.

> 1. While the ontology technology allows multiple inheritances among classes and also among properties, the object-oriented modeling allows only single inheritances. "

Don't stuck on only this paragraph it will be better if you can quickly jump into the research paper and go through the entire conclusion.It's really worth of reading it 🔆 .

### Where We Use Ontology 
Our prime objective is to get a clear understanding on Ontology in terms of information science.Let's go back to the [Ontology Development 101: A Guide to Creating Your First Ontology] Here they try to explain some reasons where people need to implement ontologies (https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html) it says :
 
Ontologies were first defined as “explicit formal specifications of the terms in the domain and relations among them” (Gruber 1993) and, more specifically, “a formal, explicit specification of a shared conceptualization” (Studer et al. 1998) and are used in a number of applications, including the following, as specified by Noy and McGuinness (Noy and McGuinness 2001):

> * **To analyze domain knowledge**. 
> Ontologies are the tools to provide comprehensive description of the domain of interest with respect to the users’ needs

> * **To share common understanding of the structure of information among people or software agents**.
> It is something that we see when, for example, medical information is published on, several different websites. If these websites share the same underlying ontology of the terms they all use, then computer agents can extract and aggregate information from these different sites and use it to answer user queries or as input data to other applications.

> * **To reuse domain knowledge**.
> If we want to build a large ontology, we can integrate several existing ontologies describing portions of the large domain. And on the contrary, we can reuse a general ontology to describe our domain of interest.

> * **To make domain assumptions explicit makes it possible to change these assumptions easily if the knowledge about the domain changes**.
> Hard-coding assumptions about the world in a code makes these assumptions not only hard to find and understand but also hard to change, in particular for someone without programming expertise. Besides, explicit specifications of domain knowledge may help learner to get oriented in the domain.

> * **To separate domain knowledge from operational knowledge**.
> We can describe a task of configuring a product from its components according to a required specification and implement a program that does this configuration independent of the products and components themselves.

(Ontology Development 101: A Guide to Creating Your First Ontology Natalya F. Noy and Deborah L. McGuinness Stanford University, Stanford, CA, 94305 noy@smi.stanford.edu and dlm@ksl.stanford.edu)
https://medium.com/sciforce/ontologies-and-semantic-annotation-part-1-what-is-an-ontology-1de10caf2c77

Did you recognized the term "**domain knowledge**" is repeating everywhere.Domain knowledge is a specialize knowledge in a specific field. If you have a domain knowledge in particular field people start to say you are an **EXPERT** 🥇 in that field.

## Getting to Know Semantic Web 🤝 

If you need to succeed with Ontology you must know **Semantic Web**. Another new term 🍨 .This is the right time to surf what is the term "Semantic Web"means. Semantic web consist with two words "semantic" and "web".Last word "web" is much more familiar with us; many of you may get a good score  in your high school for your web class. 

I found the most simple definition for **The Web** in Wikipedia; it says:
> _"The World Wide Web (WWW), commonly known as the Web, **is an information space where documents and other web resources are identified by Uniform Resource Locators** (URLs, such as https://www.example.com/), which may be interlinked by hypertext, and are accessible over the Internet.[1] The resources of the WWW may be accessed by users by a software application called a web browser"._

Simply  semantic web is an extension of the world wide web where it follows the W3C standards for promoting common data formats and data exchange protocols with the focus of providing common framework for data sharing and reuse.This is the summary which I have picked from Wikipedia description regarding the "Semantic Web".

> The [Semantic Web ](https://en.wikipedia.org/wiki/Semantic_Web) is an extension of the World Wide Web through standards by the World Wide Web Consortium (W3C).The standards promote common data formats and exchange protocols on the Web, most fundamentally the Resource Description Framework (RDF). According to the W3C, "The Semantic Web provides a common framework that allows data to be shared and reused across application, enterprise, and community boundaries".The Semantic Web is therefore regarded as an integrator across different content, information applications and systems.

## What is the difference between ordinary web and semantic web? 

> The term “Semantic Web” says more about how the technology works than what it is. The goal is a data Web, a Web where not only documents but also individual data elements are linked. That’s why the effort to encourage adoption of Semantic Web techniques is called the Linked Data Initiative. (See http://linkeddata.org/ for more information.)

> RDF and the Semantic Web The next step toward true Web-scale data federation must be the Resource Description Framework (RDF), which incorporates lessons from XML and improves on relational data. RDF is one of the primary Semantic Web standards, which also include RDF Schema (RDFS), Web Ontology Language (OWL), and the Semantic Protocol and RDF Query Language (SPARQL). RDF, RDFS/OWL, and SPARQL are among a number of well thought-out standards that take the page-to-page relationships of the document Web and use them to establish a method for relationships between things. This approach is much more granular and potentially powerful than the document Web.
> (https://www.pwc.com/cl/es/publicaciones/assets/pronostico-de-tecnologia.pdf)

My ultimate goal is to develop an ontology (develop a practical knowledge modeling) by myself and supporting people who are taking their initial steps towards learning ontology and practical knowledge modeling.Please note that all the merits for the contents in this page goes to above mention websites and authors who has share those things in WWW openly.

My next step  towards the [OWL Object Property Characterization](https://github.com/Nadeesha9090/Practice---Ontology/wiki/OWL-Object-Property-Characterization)   🆕 
 