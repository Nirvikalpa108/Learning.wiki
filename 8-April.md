## **Friday**
1. Other - got 4 mentors to help with Hamburg Ruby Unconf preparation.
1. Diaper - sent Chase via Slack my solution to [PR752](https://github.com/rubyforgood/diaper/pull/752) about changing an RSpec test so that our code can finally pass lol. Will pair with him on Sunday to implement. 
1. LoL - Paul did code review and we completed work on the issue! My first PR on a client project at work!

## **Thursday**
1. CRUD app - confirmed Rob remote pairing session Monday 15 April 4pm.
1. CRUD app - Reflected on Rspec work with Rob last night at Codebar and agreed next steps.
1. Blog - completed my [retro blog post](https://medium.com/@adewusi/my-first-3-months-as-a-junior-dev-1e856d0b7d90)
1. Events - Finalise Hamburg trip repayment with organisers
1. Diaperbase - Asked clarification questions on [issue](https://github.com/rubyforgood/diaper/issues/773). 
1. Diaperbase - Chase gave me some advice on how to prepare for the next issue.

## **Wednesday**
1. LoL - Completed watching [devise tutorial](https://www.youtube.com/watch?v=zJYuLebl-Js), which was super interesting and I can't wait to implement in my own CRUD app next week.
1. LoL - Scan read [devise documentation](https://github.com/plataformatec/devise) to better understand how to solve our LoL problem.
1. LoL - Sent LoL solution to Paul [off-sick today]
1. CRUD - Tried to set up a new repo as advised on the TB testing tutorial, but I got stuck on gem dependencies [Bring this problem to a Thoughtbot office hour?]
1. CRUD - Had an amazing Codebar with Rob where he introduced me to TDD and RSpec. We began refactoring my Batchit app from the posts scaffold to one based on cooks, but created by me rather than the scaffold using TDD.

_Specifically, we added the RSpec gem,  had to use an earlier version of Bundler and reinstall all the gems to match it, we wrote some tests and made them pass. Then we really practiced TDD by writing code that would ONLY make the test pass and nothing more, reading the error message that RSpec would give us and then writing the next bit of code and almost using it as a guide as to what to write next (which is really interesting for someone who is still a beginner at Rails). Overall it was an amazing experience, because I feel that the TDD style feels quite natural to someone like me who tends to think things through before actioning them. I'm really excited to use this from now on._

## **Tuesday**
1. CRUD - scoped how much time I need to complete [testing tutorial](https://thoughtbot.com/upcase/test-driven-rails)
1. Other - Finalised Hamburg trip flights and hotel
1. Diaperbase - Asked Chase if he will help me on [the next issue](https://github.com/rubyforgood/diaper/issues/773) I've identified, confirmed this and assigned himself and I to the issue.
1. CRUD - Completed CRUD testing tutorial lesson 2/8
1. LoL - Asked Paul for feedback on my method for solving LoL issue, ran the codebase locally (my first time doing it by myself yay!) and managed to solve half the issue. Agreed to pair with Paul tomorrow to complete. Watched half of a [tutorial on devise](https://www.youtube.com/watch?v=zJYuLebl-Js).

## **Monday** 

I structured my week and noted the use cases for my CRUD app, batch-it.com

Here are my notes:

### ## **Use notes CRUD app**

_Customer User journey_

Search for cooks by cuisine, price, location 
Book a cuisine, amount and delivery date 
Pay online 
Option to save payment details 
Receive confirmation email once paid
Option to register and create login 
Receive confirmation email once registered 
Receive delivery update emails 

_Cook user journey_

Read about benefits and what to do
Register - fil in form 
Modify inputs 
Receive updates when someone makes payment and is expecting delivery 

_Architecture_ 

Cooks database (name, cuisine, price, location) 
Shopping cart, check-out and payment 
User database 
2 separate apps? Like diaper and partner? Cooks and customers? 

### ## **Week structure**
Diaper, next issue tell Chase my thoughts on how I would tackle both:
https://github.com/rubyforgood/diaper/issues/798
https://github.com/rubyforgood/diaper/issues/773

LoL
https://github.com/layersoflondon/application/issues/395
(and I also already identified some other options)

CRUD: Do upcast Thoughtbot testing exercises 
https://thoughtbot.com/upcase/test-driven-rails

Blog: my first 3 months (my own retro)
https://www.atlassian.com/team-playbook/plays/retrospective
