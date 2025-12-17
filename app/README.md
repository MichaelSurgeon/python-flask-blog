# Purpose of this application

I'm currently following [roadmap.sh backend roadmap](https://roadmap.sh/backend) so I can improve my backend design skill. I have already been in the industry for around 3 years, primarily working within C#, however in my current job I have focused on Python making an agentic AI system for healthcare. Through this project, I noticed quite a lot of gaps I still have which I would like to improve on. Particularly API architecture like REST, JSON RPC, GraphQL, and so on. I will be using this project as a means to better understand the REST architecture, what it means, the principles to follow, and why. I will document my journey here.

# The foundations: what is an API first of?

API stands for application programming interface. Historically, before the existence of APIs, systems would typically run on a single server of some kind. For this, we can think of it as just a web server: a machine that houses our web application (HTML, JavaScript, etc.). The issue with this is:
A) it never scaled well
B) the user interface code was tightly coupled with the domain/business knowledge code.

A change within the business layer could cause the whole application to stop working — talk about graceful degradation, huh? As the internet grew and thousands of users became millions and millions became billions, clearly housing websites on one server was not sustainable. Furthermore, companies realized they could leverage their data to make money; thus reusable software components in which people could use to access data with a cost was favorable.

APIs allow us to create reusable software components, much of which could be referred to as microservices. However, APIs are more than just a reusable code block: they act as a black box that the client (User Interface) can call in order to request information without knowing the internal implementation. This does two things:
1. It allows the reusable code block to change internally without the user interface having to directly change unless the contract between them changes.
2. It makes adding more features and logic easier, thus becoming easier to maintain.

Let's look at a common kitchen example. Imagine the following:

1. Customer sits at a table and looks at the menu (User interface)
2. The waiter comes over and takes the customer's order, i.e., salmon (API)
3. The waiter gives a ticket to the kitchen requesting a salmon (Server with data)
4. The salmon is given back to the waiter, who then gives the salmon back to the customer

From this, we see simply APIs are a means of fetching information from a given resource requested by the user interface.

User <--> User Interface <--> API <--> Resource (Database, file, website, etc.)

This reduces complexity in our code and allows us to independently deploy each layer of an application, allowing us to control scale, throughput, authentication, amongst other things.

This ideation was first established in the 1940s and is still the most prominent type of web communication.

# API Architecture

Now we know what an API is, how does this actually work? Well, if we think about how the internet actually works, it's effectively a large distributed system made of a network of routers and other networking equipment. Each device, whether that be a tablet or a mobile phone, has a unique identifier called an IP address, which is the location of said device in the network. The networking equipment communicates through cables, sending bytes of information through them via electronic signals.

So when we are communicating with one device to another in a traditional sense, i.e., a client server to a database server, the client is requesting specific information from the database server. In order to do this, we use a theoretical process called the OSI layer, but for simple measures, we will talk about two parts of this: the application layer and the transport layer, very briefly.

When we send information over a network, we need to use a protocol called HTTP (Hypertext Transfer Protocol). This protocol puts data into a specific format. We have a request URL (Uniform Resource Locator), which is the location of the server we are requesting from. We have a method — for now we will use GET, which means we are getting information. We then have a request body. This body contains information the server might need to get the information you are looking for from the database, like record_id, for example. Once we have presented the data within this format, the data moves onto the transport layer. For HTTP, typically we are looking at another protocol called TCP (Transmission Control Protocol). The TCP protocol takes the HTTP message and breaks the data down into chunks, does a handshake with the requested server to ensure data can flow through what we call cables. Once established, it sends it off and we get a response back from the database server. This is a very simplified version. We have other parts that happen in this, i.e., attaching the address of the server through Internet Protocol and even the hardware translating data bytes into electronic signals.

So if that's how the internet works, how does that work in code? Most programming languages have built-in HTTP clients like `httpx` for Python and `HttpClient` for C#, so from a programming perspective, all we really need to do is conform to what the client is wanting from us, i.e., the body, the URL, etc. These clients then have accessible methods like `get`, `send`, `post`, etc., which will handle all the underlying communication so we don't technically have to worry too much about this space. There are exceptions, i.e., performance, but it's not something we have to worry about at this point.

So now we know that APIs are reusable code components built with data in mind. We know in order for these to work, they use the OSI layer to transport data through means like HTTP, TCP, IP, and hardware. And that most languages have an HTTP client which handles the heavy lifting. How do we build APIs?

There are various forms of different API architectures we can use. API architectures are just a set of pre-defined rules we follow in order to implement an API. There are a few, for example:

- REST
- GRPC
- GraphQL
- SOAP

In this project, I will be focusing on a REST API.

# What is REST

REST is a type of API architecture which stands for Representational State Transfer. As mentioned before, it's just a set of predefined rules we can use for building out APIs. Each architecture has its own set of rules and use cases.

Roy Fielding invented REST in his famous dissertation in 2000. This was known as PURE REST. Nowadays we hardly see this, as it's great in theory but pragmatically harder and more complex. So we focus more on Pragmatic REST, which evolved from PURE REST in 2009. I will cover both though, as they are very similar bar a few differences.

# Pure REST

As mentioned before, PURE REST was invented in 2000 and it came with 6 main principles/constraints:

- **Uniform Interface**
  The constraint of uniform interface is relatively simple. Fielding just wanted to state that any request to the API/Server looks similar and is not hugely different per request — as in the structure, not the content. In order to achieve this, he laid out 4 different principles within uniform interface:
    - **Identify resource** – Every resource the API accesses has its own unique URL like `/orders` and should be a noun/actual name of the resource.
    - **Use representation** – When giving the requested resource back to the client, you don't provide the actual resource; you provide a representation of that through some means of generic formatting like JSON. (Theoretically will never happen anyway because the actual resource should be on a separate server.)
    - **Self-descriptive messages** – Each response from the server should explain what it is clearly and what can be done next.
    - **Hypermedia (HATEOAS)** – The client only knows the starting URL of the server; it discovers all available actions through responses from the server.

- **Client-Server**
    This effectively just means we should have a client (UI) and a server (API) that are separate for loose coupling and improved portability, i.e., the server can be used on other clients and the client works on multiple platforms. The benefit is we can scale each component individually and each component can evolve independently.

- **Stateless**
    Each request to the server should contain all information required in order to provide a representational response of the resource. The server should not contain sessions or previous state and should be purely a black box. In the real world, this just means we use things like token authentication, where we authorize each request to the server every time so we don't rely on the server knowing the session. This is easier to scale horizontally, as you're not worried about what is stored in memory on the machine; furthermore, for each deployment, nothing is lost.

- **Cacheable**
    Response from the server should state whether the data is cacheable; if it is, it should state how long for. In the real world, we set this through a `Cache-Control` header notifying the client it can cache the response for X amount of time.

- **Layered System**
    REST caters for a layered architecture, i.e., you might have an entry point which is what the client calls; however, authentication, etc., can be handled by another layer — it does not all have to be in one layer. As long as the client is not impacted.

- **Code On Demand (optional)**
    Server can respond if needed with executable code like JavaScript to enhance the client's capabilities. I'm pretty sure this is not used often.

# Pragmatic REST

Over time, PURE REST developed its flaws:

1. Harder to test with hypermedia: supplying links back to the client for the next action is cumbersome as you have to test and mock each underlying module.
2. It's not scalable: imagine you have 3 clients — mobile, web, and tablet — and each has its own navigation path. Then automatically, the server has to change to accommodate, which can become complex very fast.
3. Endpoints are very restrictive and ambiguous: if we have only nouns as endpoint names and we are changing status, it's not super obvious what’s changed without looking at the body. Thus, some verbs are okay.

So with that said, what was the evolution from PURE to Pragmatic REST? Well, we keep all the good and replace some of the bad. Endpoints are still resource-based; however, we can be a bit more free with verbs in the URL and not strictly nouns. Documentation is favored over hypermedia links, as they are cumbersome and complex. We still use HTTP verbs like POST and GET. Furthermore in some RESTFul apis we see people version different endpoints and resources which is more explict that pure rest.

To put it simply, Pragmatic REST is just PURE REST with some verbs and no hypermedia links, while still keeping the benefit of resource-based endpoints and statelessness for scalability.

# REST vs RESTful

I'm not sure why, but some developers — even experienced ones — can't answer the following question:

`What's the difference between REST and RESTful?`

Well, the answer is really simple. REST is the API architecture constraints we follow, and RESTful is just a server that implements REST. That's it.

# The RESTful 'ness' test

To better understand if a server is adhering to REST constraints, Leonard Richardson developed a model called the Richardson Maturity Model (RMM), which allows us to classify how `RESTful` a server/API/service actually is (although the model is not just restricted to REST).

This model is broken down into 0-3 stages:

## Stage 0 - The Swamp of POX (Plain Old XML) — in our case JSON
This describes the least RESTful API: an API that has POST endpoints split by service like `/bookingService`, in which each endpoint can perform a whole host of different operations. Systems like this more define remote procedure calls than RESTful; therefore, these types of APIs are not considered RESTful, as they define procedures/actions, not resources.

## Stage 1 - Resources
This describes an API in which its POST endpoints are separated into actions instead of just one endpoint per service, e.g., `/bookingDestinations`. You can still identify the scope of each URL but not inherently its underlying operation. This type of API is also not RESTful but is moving in the right direction.

## Stage 2 - HTTP Verbs
This describes an API that is making use of the correct HTTP verbs such as GET, POST, PUT, DELETE, etc., and each URL is further specialized by resource, e.g., `/destinations`, `/reservations`, `/rooms`. This is what we define as a semi-RESTful API.

## Stage 3 - Hypermedia (HATEOAS)
This describes a system that responds with links showing the client what actions are available, and the client does not need to know all URLs (i.e., links over documentation). Each type of URL is resource-based. This is defined as a fully RESTful API.

The next time someone says they are building a RESTful API, are they really?

[Richardson Maturity Model - Wikipedia](https://en.wikipedia.org/wiki/Richardson_Maturity_Model)

# Why REST?

REST architecture has evolved over the years; however, the fundamental benefits remain the same. The next time someone asks "Why REST?" you can respond with something like this:

- REST allows for scalable architecture due to its stateless approach, ensuring horizontal scaling and encapsulation decoupling the client from the server.
- REST is resource-based, fostering extendability straight out of the box.
- REST allows for layered architecture and caching, becoming a black box to the client, promoting decoupling, and easier portability and maintenance.