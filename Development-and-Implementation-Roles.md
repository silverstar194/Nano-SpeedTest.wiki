Outlined below are the eight roles I believe would serve to evenly spread responsible and workload. Everyone is bring a different mix of experience and skills so I am sure everyone will find something of interest. No one is going to know everything within the role so pick something that you want to learn about.

### AWS Architecture and Management Engineer (Jacob)
* Willingness to read and digest vast documentation
* Strong grasp of Linux
* Understand scalability and reliability vs cost
* Strong cloud computing skills

**Responsibilities:**

The AWS Architecture and Management will setup the needed servers, autoscaling, databases, Nano nodes and other AWS services we will need to develop and deploy. They will also be responsible for CloudFlare integration and mitigating potential DDOS attacks. Once setup responsibility will fall to documentation, clarity in proper use cases for each AWS service and explanation to other team members.

### Django Backend Development Engineer (Matty)
* Strong Python skills
* Experience with model, controller, view philosophy
* Strong grasp of OOP and object relations 

**Responsibilities:**

The Django Backend Developer will be responsible for handling design and development of backend. This included proper models for data storage, proper integration with frontend and calling code written for Nano transactions. They will also work closely with the AWS Architecture to deploy the final backend server to AWS.

### Nano Transactions and PoW Management Engineer (Mitch)
* Understanding of distributed systems 
* Strong python skills
* Experience with REST APIs
* Experience with cryptocurrencies 

**Responsibilities:**

While the Django Backend Developer is responsible for the website's backend, the Nano Transactions and PoW Developer is responsible for making the Nano Transactions happen. They must design and implement how transitions are made and sent, how PoW and dPoW is handled, how PoW caching happens, how multiple transactions are scheduled, etc. While there are existing Python libraries to integrate with for much of the heavy lifting customization is sure to be needed.

### Nano Node Architecture, Maintenance and Timing Engineer (Sophia)
* Strong knowledge of C++
* Strong Linux and command line skills
* Strong knowledge of UDP and TCP protocols
* Experience with Wireshark and network packets
* Willingness to learn Nano protocol in depth

**Responsibilities:**

1). Setup needed Nano Nodes with help of AWS Architecture developer

2). Given a transaction from the Nano Transactions and PoW Developer record the time is hits the Nano network and record end time when Nano nodes accept the transaction as confirmed.

This role is likely to be on the more difficult side. Currently there is no good way to time transactions and the exact worked needed to do so is unclear. Talking with Nano community members the best way to time transactions is likely to involve custom C++ code within the Nano node or monitoring packet traffic for transactions over several nodes. Strong C++ and network skills will be gained in this role.

### Frontend Implementation Engineer (Ben)
* Strong Javascript skills
* Prior experience with Ember, Angular or similar
* Strong communication skills
* Work closely with UI Design and UX Management role

**Responsibilities:**

The frontend developer will be responsible for making the UI designer's dreams come true by leveraging a frontend framework like Ember or Angular. They will also would closely with the backend developer to ensure data is transferred properly from the backend.


### UI Design and UX Management Engineer (Other Sean)
* Prior Experience with UI design 
* Work closely with Frontend Implementation role
* Willingness to work with other Nano project leaders
* Business experience

**Responsibilities:**

The UI and UX engineer is responsible for making sure the user has an excellent experience on the website. You are likely to work closely with experts in the Nano community, run surveys on Reddit, develop UI mockups and flowcharts and interface directly with the Nano Core team. Ultimately the website's feel and look is in your hands.  

### Project Manager (Sean)
* Oversight of all project areas
* Strong understanding of overall design
* Strong communication skills and time management 
* High availability 

**Responsibilities:**

Coordinate development across roles, provide leadership and clarity in deadlines and goals. Understand system as a whole and guide cross roles designs and decisions. Update documentations, track design decisions, ensure maintenance of quality. Provide all roles with tools and resources for success.

### Quality Control/Security Specialist (Eric)
* Ability to manage CloudFlare services 
* Implement AWS key management services and secure parameter storage
* Willingness to tackle in depth problem areas that arise
* Keen eye for quality control
* Ability to joggle several issues simultaneously
* Extreme attention to security concerns
* High availability 
 
**Responsibilities:**

Your role is to help everyone succeed by helping where need. by providing support, insight and problem solving to team members as issues arise. Additional, provide support to teammates to meet goals and deadlines and fill gaps where scope is greater than anticipated.

