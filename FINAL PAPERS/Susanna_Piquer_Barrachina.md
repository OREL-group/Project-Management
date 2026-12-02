## The Right Price: An Open-Source Price and Stock Tracker for Small Online Stores
Susanna Piquer Barrachina, Fall 2026, [spiqbar.github.io](https://spiqbar.github.io/)

### Introduction and Project Vision

Setting a price is one of the hardest decisions for a small online store. The owner has to think about many things at the same time: the value of the product, what makes it different from the competitors, and the strategy to sell it. All of this has to become one number. If the price is too high, few people will buy the product. If it is too low, the store will not earn enough money to keep selling it. This is why it is so important to watch what competitors do. They sell similar products, and every company wants to win as much market share as it can.

I know this problem from personal experience. My family has an online store in Spain that sells plant and agriculture products, such as plant protection products and seedlings. I worked there for several summers, and I saw the pressure of setting a price and how my father deals with it. Today the prices from suppliers are higher and everything is more expensive. Even so, the business needs to make a profit, or it cannot keep going. But prices cannot go too high either. New customers will not buy, and loyal customers will move to other stores. But other businesses in Spain sell the same products, and the price difference is often a matter of cents. Even one cent above or below can make a customer change their mind.

My vision for this project is to help small online stores find the right price, one that keeps them profitable and competitive, without checking competitors by hand.

This should be an open-source project and not a paid product. Every company in the world needs to do this analysis. The tool exists to help them, so it should be open to them. It can also get better with the opinions and new ideas of more people. In this paper, I describe the tool and how I would manage it as an open-source project using three principles from the course: technical debt, community building, and automation.

### Project Description

The tool works in a few simple steps (Figure 1). First is the setup. Together with the store, we choose between 5 and 10 competitors and between 20 and 50 products to follow. Then the daily scraping starts. Each day, a Playwright script opens the website of each competitor, finds each product, and reads its price and stock. There is one connector for each competitor store. In the MVP this runs once a day, but in the future it could run every hour or even more often.

All this information is stored in a SQLite database, like a photo of that day: price, stock and date. Then Pandas cleans the data and compares it with the day before. If a price has changed or a product is out of stock, the tool sends an alert. The store only receives an alert when something important happens, so the owner does not need to check every day. Finally, a Plotly dashboard shows how prices change over time and where the store stands compared with its competitors. The tool is not only for setting the first price of a new product. It is useful every time the market changes.

| ![](Susanna_Piquer_Barrachina_fig1.png) |
| :--: |
| <b>Figure 1.</b> How the tool works in the MVP |

Table 1 shows the tools I chose. The choice of Plotly is especially important. Last year I took a data visualization course, and I learned that data is important, but how you present it to people is even more important. Some charts show data in a way that is not true. Store owners will make price decisions based on these charts, so they must be honest.

| Tool | Role | Why I chose it |
| :-- | :-- | :-- |
| Python | Main language | For me it is the best language, with many libraries |
| Playwright | Scraping | I have used it before and it worked very well |
| SQLite | Storage | The easiest way to start an MVP, no big and expensive database |
| Pandas | Cleaning and comparing | Easy to clean data and compare it with the day before |
| Plotly | Dashboard | I can build the charts exactly as I want, not with default designs |

<b>Table 1.</b> Tools of the MVP

I did not choose bigger tools because this is an MVP. A project should not start by putting a lot of effort into things that have not been tested in real life. For me, the MVP is always the first step: as fast and simple as possible, even if it is not perfect. This follows the build–measure–learn loop of The Lean Startup (Ries, 2011): you release an MVP, get feedback from the market, improve it, and release again. Without this loop, you cannot know if the product really works. The MVP does not include PostgreSQL, the cloud, Docker or proxies. For now, it is a service that runs locally on one computer.

The early adopters are small businesses that spend too much time looking at competitors and deciding prices. Big companies have people dedicated to this, but in a small company one person does many jobs. I want to start with three or four small stores that try the tool and give me feedback. The contributors are people who feel the same as me and want to help small companies do better. Many of them will use the tool themselves, so they will want to build it and add new ideas.

### Three Course Principles

#### Principle 1: Technical Debt

The MVP takes on technical debt on purpose. Everything that is not in the MVP is debt that we will need to change later (Table 2). This is OK because my goal is to test the tool quickly with a couple of pilot stores without paying anything.

| Debt in the MVP | When I will pay it |
| :-- | :-- |
| SQLite instead of PostgreSQL | When SQLite starts to work slower and we need a bigger database |
| Runs locally, no cloud, Docker or proxies | When the project reaches 10 stores, or scripts fail 3 times a week |
| Dependencies (Playwright, Pandas, Plotly) | Always: a system checks for new and better versions |

<b>Table 2.</b> Technical debt of the MVP and the triggers to pay it

The most difficult case is when a store changes its website and nobody fixes the connector. My idea is a system that runs all day and checks if something has changed. If a connector breaks, the system sends an alarm so someone can fix it, or it restarts the Playwright connector to find the new price.

To keep the debt visible, I will write comments in the code that show where the new parts will go. The GitHub board will also have a column such as "MVP version 2", with everything that is missing, both my ideas and the ideas of other people.

For now, the project will not accept AI-generated pull requests. AI adoption in coding can increase technical debt by 30% to 41% (Alicea, 2026), and that is too much for a small project to deal with. In a future version, AI could be added to the dashboard or to other steps of the process.

#### Principle 2: Community and Issue Scoping

When a new contributor arrives, they should find a very good README, a CONTRIBUTING file, and issues tagged "good first issue" that show them where to start. A short presentation video could also explain the project. The most important things they should see are the vision of the project, where everything is located, and how they can start. They should also have a contact to ask about any problems or doubts.

Issues come in different sizes. Table 3 shows an example of each size in this project. One store connector is a good micro-contribution because it is a small step. If everyone does one small step, the project improves in less time.

| Size | Example in this project |
| :-- | :-- |
| Earth shot: small and simple | Create a SQLite table to store product prices, or add a connector for a new store |
| Moon shot: can be divided into Earth shots | The alert system: detect the change, send the alarm, make tests, write the documentation |
| Mars shot: needs many linked issues | Grow from a few stores to hundreds, which needs the cloud, PostgreSQL and proxies at the same time |

<b>Table 3.</b> Earth, Moon and Mars shots

The Kanban board is very important for this project (Table 4). One example of an issue on hold is improving the database. As explained in the technical debt section, the MVP does not need it yet, so it waits until the triggers appear.

| Column | What goes there |
| :-- | :-- |
| To Do | Things we need to do. New people, or people who finished an issue, take one from here |
| On Hold | Issues we cannot do now because other priorities come first |
| In Progress | Issues someone is working on, so everyone knows who does what |
| Urgent | Things that are failing right now. First priority |
| Future | Bigger problems for future versions |
| Done | Everything finished, so we can see all that we have done |

<b>Table 4.</b> Columns of the Kanban board

I will look for contributors among data science and computer science students, and junior programmers who know Python and want to improve their portfolio. I will search for them in tech clubs, hackathons and forums, and with "good first issue" labels on GitHub. To keep them, I thought about what would make me stay in a project: fast answers, people saying thank you, or even my name in the README. For me, the most important thing in a project is people: good communication and good team spirit. I will try to make this not just a group of people, but a real team that helps each other and shares the same vision.

To avoid burnout and saying yes to everything, I will set a specific time in my schedule for maintenance, for example once a week. That way the work stays concentrated and does not spread over the whole week. The key is to be effective and consistent.

#### Principle 3: Automation and Development Cycles

Scraping needs short cycles because websites change without warning, and they change very fast. With a lot of stores, these changes happen even more often. For this reason, automation is a key part of the project (Table 5).

| I will automate | I will not automate |
| :-- | :-- |
| Checks every hour that everything works and the connectors give correct results | Decisions about the important things, like priorities |
| Tests and code format on each pull request. If they fail, it cannot be approved | Welcoming new people: they get a personal message, without automation or AI |
| Labeling, so it is easy to know where everything is | |
| An alert when a pull request has been open for too many days | |

<b>Table 5.</b> What the project automates and what stays with people

Each pull request will also follow the same checklist: what changes, how it has been tested, and whether the documentation has been updated. Before adding bots, I need to check if they cost money. Welcoming new people only with automatic messages may make them feel ignored. I want to treat people as I like to be treated.

The alert also has to decide if a price change is real or just noise. This depends on the price of the product. For a cheap product, a change of 1, 10 or 20 cents makes a difference. For a more expensive product, 10 cents is not that much. So I could create a classification by product price, to decide which changes are important and which are noise.

Automation also has risks, as we saw in class: notification noise and a false sense of control. The biggest risk is a scraper that fails silently. The hourly checks will detect it, put the issue directly in "Urgent", and notify all contributors, so the first person who is available can fix it. If nobody can, I will do it as the maintainer.

### Roadmap and Sustainability

The project has four milestones (Figure 2). Milestone 1 is the pipeline: a Playwright scraper for just one store, connected to SQLite, and a README. It tests if this combination works and documents everything, so we know how to do it with other companies. Milestone 2 is insight: the dashboard, the alerts and the automatic tests. The dashboard is very important, because it is the final product that customers will see. The alerts should not be overwhelming, so this milestone also decides how to alert and to whom, for example by notification or email. Milestone 3 is the pilots, with 3 or 4 stores. We will ask them for feedback with a questionnaire: what they want, what they liked and what they did not like. This is also when the first community connectors start. Milestone 4 scales the MVP with PostgreSQL, the cloud and proxies. Each milestone should take one or two weeks. The Playwright pipeline of Milestone 1 could be ready in one week. Finding the early adopters in Milestone 3 may take one or two weeks, because it depends on whether they like the tool.

| ![](Susanna_Piquer_Barrachina_fig2.png) |
| :--: |
| <b>Figure 2.</b> Project roadmap |

Versions will be numbered in the simplest way: 0.1, 0.2, and so on. The alpha versions are for testing, inside the project, during Milestones 1 and 2. The beta is the version that the 3 or 4 pilot stores use in Milestone 3, before the tool is ready for more stores.

When the MVP grows, the project will need to pay for the cloud and for proxies. To pay for this, the project will charge the stores for installation and support, as Red Hat does (Alicea, 2026). The price will be transparent and very cheap. The first month will be free, so the store can see if the tool works for them, and after that it could be a subscription. GitHub Sponsors could also help, because it is optional and GitHub does not take any commission. I do not think crowdfunding is a good option for this project. The goal is only to cover costs. Earning more would allow more time for the project, but it does not fit the vision: the tool is designed to help people.

The project will use the AGPL license. I think it is the best way for all of us to grow together, and it protects the community. Some companies may not like it, but it does not help the community if a big company copies the tool and sells it.

Scraping is also a legal and ethical question. Prices are public data and they are not personal, so they are not affected by the GDPR. But many websites prohibit scraping in their terms of use. So the tool will first read the terms of each website. If they allow scraping, the tool collects the data. If they prohibit it, the tool only saves the link to the product page and shows it in the dashboard, in a list that says: "we also found these products, but this tool cannot access their data". The store can then enter the price manually, and all the charts update automatically. For ethics, the rules are to respect the robots.txt of each website, to make few and slow requests with wait times so the server is not overwhelmed, to never enter areas with a login, and to save only price and stock.

Table 6 shows how the project will measure success.

| KPI | Why |
| :-- | :-- |
| % of daily scrapes completed without breaking | Shows if the connectors are healthy |
| Number of active store accounts | Shows if the tool is useful |
| Time to alert after a competitor's price change | Shows if the alerts are fast enough |
| Changes in the prices of the stores that use the tool | Shows if they change their prices with our recommendations |

<b>Table 6.</b> Key performance indicators

### Conclusion

Applying these three principles taught me a lot. The first one is technical debt. Before this class, I did not think about it. The projects I did at university were one-time works, and I had never deployed an entire tool and maintained it. In the real world, technical debt is very serious, because it conditions how a project improves, grows and expands.

The second one is community. At first I did not like open-source projects. Everything was free, and I did not understand why people worked on them if they did not earn any money. After learning how a community works, I see the benefits with different eyes. It has also motivated me to contribute to other projects that I find interesting.

The third one is automation and development cycles. Many things we do every day can be automated, and that saves time to think of new ideas. In my past projects, each person just worked on their own part. Now I see how important sprints and milestones are. I had heard about Agile and Kanban before, but now I understand them more deeply. I once created a startup, and it did not go well. I think that with this methodology we could have done much better.

This course has opened my mind. The first real step I will take after the course is to apply this methodology not only to coding projects, but to my everyday life and my future work. I will start with my family's business. I will teach my father and my family what I have learned, and try to apply Kanban and sprints there. A Kanban board would be the best option, so everyone knows what to do when they have a little free time and are not attending clients.

### References

Alicea, B. (2026). *IS 340: Integrative Project Management*. University of Illinois Urbana-Champaign. https://github.com/OREL-group/Project-Management

Ries, E. (2011). *The Lean Startup: How Today's Entrepreneurs Use Continuous Innovation to Create Radically Successful Businesses*. Crown Business.
