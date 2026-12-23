# My Book Collection:

Books are a great way to make your knowledge about something a bit more concrete and make sure you are up to date with current market expectations and skills needed for your function.

There are also some books that allow us to become a better version of ourselves or in general can teach us topics and skills that may be needed during our career.

## SOFTWARE

**The Pragmatic Programmer** by David Thomas and Andrew Hunt


## CAREER

**So Good They Can't Ignore You** by Cal Newport


## ON-GOING BOOKS AND READ LIST

### On-going

- **Computer Systems: A Programmer's Perspective** by Randal E. Bryant and David R. O'Hallaron

### Read list

**Computer Science**

- **Designing Data-Intensive Applications** by Martin Kleppmann
- **Introduction to Algorithms (CLRS)** by Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest and Clifford Stein
- **Structure and Interpretation of Computer Programs (SICP)** by Harold Abelson and Gerald Jay Sussman
- **Concepts, Techniques, and Models of Computer Programming** by Peter Van Roy and Seif Haridi
- **Software Craftsmanship**

**Low-Level and Reverse Engineering**

- **Operating Systems: Three Easy Pieces** by Remzi H. Arpaci-Dusseau and Andrea C. Arpaci-Dusseau
- **Practical Malware Analysis** by Michael Sikorski and Andrew Honig

**Import and Export**

- **International Logistics: The Management of International Trade Operations** by Pierre A. David
- **Comércio Exterior e Despacho Aduaneiro**
- **Curso de Direito Aduaneiro**


### Reviews :yay:

## So Good They Can't Ignore You
In *So Good They Can't Ignore You*, Cal Newport provides a compelling look at how careers are structured and why certain roles offer high pay and deep satisfaction while others do not.

At the core of the book is the concept of **career capital**—think of it as "skill currency." It is the unique, tangible value you bring to the table. The book cites a fascinating study showing that **workplace satisfaction is tied more closely to the number of years worked than to whether you initially "followed your passion."** As someone just starting my career, this resonated with me. We all want great jobs with real responsibility, where we feel essential to the company. But as a newbie, you can't change the world on day one. The gap between where you are and where you want to be is bridged by acquiring career capital.

To explain how to build this capital, the author uses the world of chess and the famous 10,000-hour rule. If a casual amateur and a professional Grandmaster both put in 10,000 hours of play, why is there such a massive skill gap between them?

This brings us to the most critical aspect of career capital: **deliberate practice**. Putting in the hours isn't enough; you have to push beyond your comfort zone. To learn and grow, you must endure the difficult, sometimes boring hours of tackling new challenges. Pushing past the plateau where most people stop is the only way to build real skill currency.

Ultimately, the corporate world operates on basic economics: supply and demand. Career capital is built by mastering niche, difficult things that other people cannot do. The most striking takeaway from the book completely flips standard career advice on its head: stop asking what the world can offer you, and start focusing on what you can offer the world.

## The Pragmatic Programmer
The Pragmatic Programmer is a book that goes over a few selected concepts for software development and engineer over the whole software lifecycle. The author starts in a very fashioned manner calling over the software enthrophy, and explaining that software is more like a living and alive matter than it is of a static one.

In fact, the book starts by explaining flawed concepts and planning may lead to broken windows, that will hurt and purge the software lifecycle and further planning.

This book presents many interesting design choices and patterns to come accress with. In one chapter for instance the author explains the claims on how he recommends the use of assertions in code, combined with testing. This links directly to another core concept of this book, decoupling.

Decoupling is where we develop software as modules, independently from each other, this way, in a perfect world, we could easily update, change, any library, data source, or module and the system will still work.

The author also goes over prototyping and how it is important to test things, prototype and focus on bullet tracing development.

This correlates perfectly with another concept presented on the book, treating software process as independent agents. In a restaurant, there are the waiter, the customer and a said pie. The customer asks for the pie, the waiter looks over, check if the pie is already there, and promises the pie to the customer.

Another waiter, across the restaurant does the same, now there is 1 pie piece, promised to 2 customers, one of them will be unhappy.

The best way to implement this is if we imagine each one as an independent actor, this actors will communicate through messages, being decoupled. Example, the customer actor will message the waiter we could say messageWaiter("food" : amount), the waiter will then only run once this message is received.

The waiter will message the actor responsible for the pie, which will return whether the pie is available and save the pie for the waiter, this goes on back and forth and this way, not only we can protect the pie, we can also have a complete idea of how the system will behave.

Besides that, if this restaurant decides to serve, ice cream, now we only need to add another item to our chef or menu agent that will handle the food items. This is completed decoupled, and everything will only run once triggered to do so. There is no shared state.

This is very useful as I was able to link with some of my personal projects as well.

Another very important concept is TDD or test-driven-development, a very interesting phylosophy that has been expanding in the SWE industry. The author though highlights that is important to make software in directed, assertive, and concious way. As oposed to making software in auto pilot mode, if you do not think about what you are writting you may end up making software by chance, luck which may pass the tests, may work, but you do not know why.

Hence the book argues it is important to write the tests yourself, only in doing so you will become better, and actually understand the code. Assuming you may want to write a test for database function call, once you do that, you realize you need additional information, a mock database, a new field, a way to assert the data is correct and further more.

To further develop the importance testing we have security concerns. In the modern age of software it is important to keep developing secure applications, these applications must fall within the security standards and TDD can be used in an attempt to further eliminate possible coding mistakes, handle buffer overflow, avoid leaving data exposed.

We may also consider the need to always update our dependencies and release constant software updates. A small delay or failure to update the program may lead to data breaches and security concerns which you definely do not want to be responsible for.
