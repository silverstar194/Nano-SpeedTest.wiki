# Live document for editing until draft 1.0 is workable:
https://docs.google.com/document/d/1O4ZmBJi4g5P6NYVU33qeHF_0Pf0JlAniyPExZ_2JKG0/edit?usp=sharing

# Requirements and Specification Document
2018-09-19, version 1.0

## Project Abstract
The main goal is to lower the entrance friction to using Nano.

## Document Revision History
Rev. 1.0 2018-09-19: initial version

## Customer
A brief description of the customer for this software, both in general (the population who might eventually use such a system) and specifically for this document (the customer(s) who informed this document). Every project is expected to find an external customer (i.e., not you). Requirements should not be derived simply from discussion among team members. Ideally your customer should not only talk to you about requirements but also be excited later in the semester to use the system.

## Competitive Landscape
Briefly identify the competitors in this market. This may need to be on a country and industry basis as the landscape varies dramatically. Any functional details about the competitive solutions should be provided. For example the known strengths or differentiating points in the competitive solutions, and also their weakness. Identifying the strengths helps ensure that we design a competitive solution; the weaknesses allow us to consider these as areas for potential differentiation. Remember there are all sorts of sources for competitive information — marketing, development, customers, the Internet, field staff, and those that we have hired from the competition — so don’t be afraid to be creative here. Note that this section may or may not be something that we want customers to see, depending on how ‘honest’ of a company as which we wish to appear. What product features can create competitive differentiators? Competitive barriers? Can a patent position be obtained in this area? What is the current patent status in this arena?

There are currently no known speed test sites for Nano. With support from the Core Nano Teams launching to a wide audience will be feasible. This should cement a competitive edge and provide a first mover advantage.

## User Requirements
This section lists the behavior that the users see. This information needs to be presented in a logical, organized fashion. It is most helpful if this section is organized in outline form: a bullet list of major topics (e.g., one for each kind of user, or each major piece of system functionality) each with some number of subtopics.

## Use Cases
Use cases that support the user requirements in the previous section. Every major scenario should be represented by a use case, and every use case should say something not already illustrated by the other use cases. Diagrams (such as sequence charts) are encouraged. Ask the customer what are the most important use cases to implement by the deadline. You can have a total ordering, or mark use cases with “must have,” “useful,” or “optional.” For each use case you may list one or more concrete acceptance tests (concrete scenarios that the customer will try to see if the use case is implemented).

## User Interface Requirements
Describes any customer user interface requirements including graphical user interface requirements as well as data exchange format requirements. This also should include necessary reporting and other forms of human readable input and output. This should focus on how the feature or product and user interact to create the desired workflow. Describing your intended interface as “easy” or “intuitive” will get you nowhere unless it is accompanied by details.

## Security Requirements
Discuss what security requirements are necessary and why. Are there privacy or confidentiality issues? Is your system vulnerable to denial-of-service attacks?

**Private Information**
* Nano Wallet Seed
* Nano Private Keys
_Todo description and solution_

**Public Information**
* Timing Statistics
* Location of Users
* IP Of Users
_Todo description and solution_

**Denial-of-Service Attacks**
* Precache PoW limitations 
* Rate limit via CloudFlare
_Todo description and solution_

**Confidentiality and User Information**

We do not believe there will be confidentiality issues as the only user information we are logging is IP address. 

## System Requirements
List here all of the external entities, other than users, on which your system will depend. For example, if your system inter-operates with sendmail, or if you will depend on Apache for the web server, or if you must target both Unix and Windows, list those requirements here. List also memory requirements, performance/speed requirements, data capacity requirements, if applicable.

### Third Party Services

**Libraries**

* Django (Backend Server)
* Ember (Frontend)
* Computing and Storage
* AWS Aurora (MySQL Database)
* AWS Elastic Beanstalk (Website Hosting) might include datebase TBD??
* AWS EC2 (Nano Node Hosting)
* AWS Lambda (PoW Generation) or dPoW TBD
* AWS Secure Parameter Storage (Private Key Storage)
* AWS Key Management Service  (Encryption Keys)

**Security**

* CloudFlare

**Performance**

Scalability, stability, and availability is very important. It is likely this site will experience high traffic (1,000s-10,000s) as well as stress tests (malicious and/or community driven). Breaking or slow down would shed a negative light on the underlying Nano core product. By using AWS Elastic Beanstalk for autoscaling as well as CloudFlare to migrate attacks the site will retain high scalability, stability, and availability.


## Specification

A detailed specification of the system. Every possible execution should be in the specification, though not every aspect need be covered in extraordinary depth. UML, or other diagrams, such as finite automata, or other appropriate specification formalisms, are encouraged over natural language.

### Diagram of System Parts and Relations
![](https://github.com/silverstar194/Nano-SpeedTest/blob/master/Diagrams/Meta%20Diagram.png)`
