# File download

This is the file download for a pdf of the research, but you can also read it below.

[Onderzoek Microservices.pdf](https://github.com/Marijn459595/characterbuilder/files/11755119/Onderzoek.Microservices.pdf)

# What type of API backend could we use for our group project application?

## What is our group project application?

Our group project application is a website on which users can create table tennis matches, with automatic ranking systems that will track a player’s wins and losses, giving them a ranking that will allow them to see how good a player is.

## What types of backend architectures are there? (library/ literature study)

Some backend architecture types are:
-	Monolithic architecture
-	Microservices architecture
-	Modular monolithic architecture
-	Serverless architecture
-	Backend-as-a-Service (BaaS)

## What is an API? (library/ literature study)

An API (Application Programming Interface) is a set of protocols and tools for building software applications. APIs specify how software components should interact and are used when programming UI components. A good API makes it easier to develop a program by providing all the building blocks.

## Why use an API? (Field/ Task Analysis)

In our group project group, we have a lot of the same programming language preferences. For backend programming, almost all of us prefer C#; for frontend programming, the preference lies in React.js. Since the project is an application for a company, it is also essential to be able to deliver our product more easily to the product owners. Splitting up the application into a front-end website and a back-end API allows the product owners to change up the website at any time, as the data the API sends will remain the same. This way, the website can be changed to any other programming language, or other changes can be made, and the data displayed will stay the same.

## What is monolithic architecture? (library/ literature study)

A monolithic architecture is the traditional unified model for the design of a software program. Monolithic, in this context, means "composed all in one piece." According to the Cambridge Dictionary, the adjective monolithic also means both "too large" and "unable to be changed." Monolithic software is designed to be self-contained, wherein the program's components or functions are tightly coupled rather than loosely coupled, like in modular software programs. In a monolithic architecture, each component and its associated components must all be present for code to be executed or compiled and for the software to run. [(Awati, 2022)](https://www.techtarget.com/whatis/definition/monolithic-architecture)

## What are the pros and cons of a monolithic architecture? (library/ literature study)

Pros:
-	Simplicity: Monolithic architectures are simple to build, test and deploy. This allows a team to get a monolithic application running relatively quickly.
-	Ease of deployment: As a single program file can be used for the application, it is straightforward to deploy.

Cons:
-	Maintainability: Monolithic architectures can be challenging to maintain because all components are tightly coupled. This means that expanding one component requires expanding the entire application.
-	Maintenance: Keeping a monolithic architecture stable can become challenging as an application grows. Changes to one component can have unintended consequences on other components. [(Davis, 2022)](https://www.openlegacy.com/blog/monolithic-application)

## What is a microservices architecture? (library/ literature study)

A microservices architecture is an architectural style for developing applications that allows an extensive application to be separated into smaller, independent services that can be developed, deployed, and scaled independently. Microservices allow agile changes and rapid iteration of each microservice because you can change specific, small areas of complex, large and scalable applications without worrying about the dependencies. [(What is Microservices Architecture?, n.d.)](https://cloud.google.com/learn/what-is-microservices-architecture)

## What are the pros and cons of using microservices? (library/ literature study)

Pros:
-	Scalability: adding more service instances allows one to scale microservices architectures horizontally. This means that only the services that need to be scaled are scaled rather than the entire application.
-	Resilience: microservices architectures are more resilient because if one service fails, it does not affect the entire application.
-	Flexibility: microservices architectures allow for greater flexibility because each service can be developed and deployed independently.

Cons:
-	Complexity: microservices architectures can be more complex because more moving parts exist. This can make it more challenging to develop and test.
-	Latency: In a microservices architecture, each service must communicate with other services through APIs. This can add latency and increase network traffic. [(Advantage of Microservices, n.d.)](https://www.javatpoint.com/advantges-and-disadvantages-of-microservices), [(Nemer, 2019)](https://cloudacademy.com/blog/microservices-architecture-challenge-advantage-drawback/)

## What is a modular monolithic architecture? (library/ literature study)

A modular monolithic API architecture is a software development approach that leverages a single, large codebase instead of multiple, isolated, small codebases. The codebase is logically divided into separate modules that can be developed, tested, and maintained independently. Each module presents itself to external applications and services as an API using protocols such as REST. A reverse proxy, API gateway or another type of messaging broker can then manage these API calls and do so among multiple modules simultaneously. [(Agamez, n.d.)](https://www.fullstacklabs.co/blog/modular-monolithic-vs-microservices)

## What is a serverless architecture? (library/ literature study)

Serverless architecture is a software design pattern where applications are hosted by a third-party service, eliminating the need for server software and hardware management by the developer [(Prothero, n.d.)](https://www.twilio.com/docs/glossary/what-is-serverless-architecture). Serverless can also mean applications where the application developer still writes server-side logic, but it’s run in stateless compute containers that are event-triggered, ephemeral (may only last for one invocation), and fully managed by a third party. [(Roberts, 2018)](https://www.martinfowler.com/articles/serverless.html)

## What are the pros and cons of a serverless architecture? (library/ literature study)

Pros:
-	Greater scalability: Serverless architectures can scale up or down automatically based on demand. You don’t have to worry about over-provisioning or under-provisioning your infrastructure.
-	More flexibility: Serverless architectures allow developers to focus on writing code without worrying about the underlying infrastructure. This means that you can build applications faster and more efficiently.

Cons:
-	Increased complexity: Serverless architectures can be more complex than traditional architectures because they involve multiple services and components.
-	Third-party dependence: Since the application is run on a third-party server, you depend on this third party. If they change their terms, you have to either go with the new terms or look for a new provider. This also means more people may access the application’s data, opening up more cyber-attack opportunities.

## What is Backend-as-a-Service? (library/ literature study)

Backend-as-a-Service (BaaS) is a cloud service model in which developers outsource all the behind-the-scenes aspects of a web or mobile application so that they only have to write and maintain the front end. Using a BaaS, you will outsource running and maintaining servers to a third party and focus on the front-end or client-side development. [(What is BaaS?, n.d.)](https://www.cloudflare.com/en-gb/learning/serverless/glossary/backend-as-a-service-baas/)

## What are the pros and cons of Backend-as-a-Service? (library/ literature study)

Pros:
-	Reduced development time: BaaS can help reduce development time by providing pre-built backend services that can be easily integrated into an application.
-	Lower development costs: BaaS can help lower development costs by reducing the time and resources required to build and maintain a backend infrastructure.
-	Scalability: BaaS can help improve scalability by providing scalable databases and APIs.

Cons:
-	Limited control: BaaS can limit control over the backend infrastructure because a third-party provider manages it.
-	Security concerns: BaaS can raise security concerns because sensitive data is stored on a third-party server.
-	Vendor lock-in: BaaS can lead to vendor lock-in because it can be difficult to switch providers once an application has been built on a specific platform. [(Batschinski, 2022)](https://blog.back4app.com/backend-as-a-service-baas/#Advantages_and_Disadvantages_of_a_BaaS)

## What type of API backend would best fit our group project application? (Field/ Task Analysis)

Backend-as-a-Service would not be an option because we want to write the application ourselves. We also don’t want to use a third party, so a serverless architecture is not an option either. This leaves us with the choice between microservices, monolithic, or modular monolithic architecture. Since our application is meant to keep growing between different milestones, a monolithic architecture may not be the best choice because the backend needs scalability. To counteract the complexity issues of microservices, I believe that a modular monolithic architecture may be the best option. This architecture has the increased scalability we’re looking for while also keeping the advantages of not having to manage a lot of separate APIs and keeping the complexity slightly lower.

## What kind of backend is popular in the 'real world'? (Library/ Available Product Analysis)

After researching what types of backend architecture are used more often in websites we use daily, Microservices are easily the most popular. Many applications use microservices to manage their application backend. A few examples are Amazon, Netflix, Uber, and Etsy [(4 Microservices Examples: Amazon, Netflix, Uber, and Etsy, 2023)](https://blog.dreamfactory.com/microservices-examples/#examples). In contrast, finding an example of an application that still uses a monolithic architecture is very hard. However, It is worth noting that many companies that now use microservices started off using a monolithic architecture instead. [(Trajanov, n.d.)](https://adevait.com/software/why-most-startups-dont-need-microservices-yet)

## Bibliography

4 Microservices Examples: Amazon, Netflix, Uber, and Etsy. (2023, May 25). From DreamFactory: https://blog.dreamfactory.com/microservices-examples/#examples

Advantage of Microservices. (n.d.). From JavaTPoint: https://www.javatpoint.com/advantges-and-disadvantages-of-microservices

Agamez, S. (n.d.). Modular Monolithic vs. Microservices. From FullStack Labs: https://www.fullstacklabs.co/blog/modular-monolithic-vs-microservices

Awati, R. (2022, May). Monolithic Architecture. From TechTarget WhatIs: https://www.techtarget.com/whatis/definition/monolithic-architecture

Batschinski, G. (2022). What is BaaS - Backend-as-a-Service? From Back4App: https://blog.back4app.com/backend-as-a-service-baas/#Advantages_and_Disadvantages_of_a_BaaS

Davis, A. (2022, November 5). The Pros and Cons of a Monolithic Application Vs. Microservices. From OpenLegacy: https://www.openlegacy.com/blog/monolithic-application

Nemer, J. (2019, November 13). Advantages and Disadvantages of Microservices Architecture. From Cloud Academy: https://cloudacademy.com/blog/microservices-architecture-challenge-advantage-drawback/

Prothero, D. (n.d.). Serverless Architecture. From Twilio Docs: https://www.twilio.com/docs/glossary/what-is-serverless-architecture

Roberts, M. (2018, May 22). Serverless Architectures. From MartinFowler: https://www.martinfowler.com/articles/serverless.html

Trajanov, T. (n.d.). Why Most Startups Don't Need Microservices. From Adeva: https://adevait.com/software/why-most-startups-dont-need-microservices-yet

What is BaaS? (n.d.). From Cloudflare: https://www.cloudflare.com/en-gb/learning/serverless/glossary/backend-as-a-service-baas/

What is Microservices Architecture? (n.d.). From Google Cloud: https://cloud.google.com/learn/what-is-microservices-architecture