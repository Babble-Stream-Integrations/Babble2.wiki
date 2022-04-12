## PlannerBot#02 - Learning Story
This page documents all my learning goals and sources for the specific User Story shown in the title.
It also shows the implementation of my learnings in the code of my current project, by clicking the "[x]" behind a topic, when available.
The implementation link leads to a specific commit and highlights the most relevant top-level code on the basis of the learning source.


Tip: Use Ctrl + Shift + Left-Click to open a link in a new tab (⌘-click for Mac)

**What knowledge is missing?**  
- Send message in a specific channel without the use of a command
- Use markdown syntax is automatic messages
- Execute something every day at a specific time
- Start and keep track of timers

**What have I learned?**
> Set up project [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R14)  
> &emsp;https://discordjs.guide/preparations/#installing-node-js  
> &emsp;https://discordjs.guide/creating-your-bot/

> Get Discord bot token [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R14)  
> &emsp;https://discordjs.guide/preparations/setting-up-a-bot-application.html#your-token

> Set up ESLint with airbnb [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-6884918dc8291219be508e05e28965b958c734def85324f3b53858ea4702090fR7)  
> &emsp;https://medium.com/@Tunmise/set-up-eslint-with-airbnb-style-guide-in-5-minutes-d7b4cc5707f8

> Where to call dotenv for environmental variables [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R5)  
> &emsp;https://stackoverflow.com/a/58697426

> Setup TypeScript [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-b55cdbef4907b7045f32cc5360d48d262cca5f94062e353089f189f4460039e0R1-R101)  
> &emsp;https://www.youtube.com/watch?v=1UcLoOD1lRM

> run TS immediately [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-7ae45ad102eab3b6d7e7896acd08c427a9b25b346470d7bc6507b6481575d519R7)  
> &emsp;https://www.npmjs.com/package/ts-node

> Send message in specific channel [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R10-R11)  
> &emsp;https://discordjs.guide/popular-topics/faq.html#how-do-i-send-a-message-to-a-specific-channel

> Execute task at specific time [[x]](https://github.com/JoJ3o/PlannerBot/commit/da69a84cfb467819710e9f77840c2b8d8a7c4d49#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R13)  
> &emsp;https://blog.abelotech.com/posts/nodejs-scheduler-cron-timeout-interval/#tasks-execution-at-specific-times

> Send message to multiple channels [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://stackoverflow.com/a/69332765

> Overwrite Airbnb turning off ForOf-statements (not used)  
> &emsp;https://stackoverflow.com/a/42237667

> Airbnb forEach instead of ForOf [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://github.com/airbnb/javascript#iterators-and-generators

> setInterval & clearInterval [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://www.w3schools.com/js/js_timing.asp

> setInterval vs recursive setTimeout function  
> &emsp;https://stackoverflow.com/a/26370124  
> &emsp;https://www.technicalfeeder.com/2021/06/recursive-settimeout-vs-setinterval/  
> &emsp;https://www.technicalfeeder.com/images/recursive-function-setTimeout-setInterval.png

> Call clearInterval from without the setInterval function [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://stackoverflow.com/a/16599921

> Execute the setInterval function without delay the first time [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R42)  
> &emsp;https://stackoverflow.com/a/6685414

> Custom emoji in message [[x]](https://github.com/JoJ3o/PlannerBot/commit/8b3fec9b0968e3a7cd39758e88ada2453c0dfa1d#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R34)  
> &emsp;https://github.com/Rapptz/discord.py/issues/390#issuecomment-259807906

**How did I apply my new knowledge?**  
Immediately into the project: [github link of pullrequest](https://github.com/JoJ3o/PlannerBot/pull/1)

**How did I transfer my new knowledge to my peers?**  
Practical showcase to the dev team and by sharing this document containing all my helpful learning sources I used + a link to the top-level implementation in our code for most of the used sources.

&copy;JoJ3o

## PlannerBot#02 - Learning Story
This page documents all my learning goals and sources for the specific User Story shown in the title.
It also shows the implementation of my learnings in the code of my current project, by clicking the "[x]" behind a topic, when available.
The implementation link leads to a specific commit and highlights the most relevant top-level code on the basis of the learning source.


Tip: Use Ctrl + Shift + Left-Click to open a link in a new tab (⌘-click for Mac)

**What knowledge is missing?**  
- Send message in a specific channel without the use of a command
- Use markdown syntax is automatic messages
- Execute something every day at a specific time
- Start and keep track of timers

**What have I learned?**
> Set up project [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R14)  
> &emsp;https://discordjs.guide/preparations/#installing-node-js  
> &emsp;https://discordjs.guide/creating-your-bot/

> Get Discord bot token [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R14)  
> &emsp;https://discordjs.guide/preparations/setting-up-a-bot-application.html#your-token

> Set up ESLint with airbnb [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-6884918dc8291219be508e05e28965b958c734def85324f3b53858ea4702090fR7)  
> &emsp;https://medium.com/@Tunmise/set-up-eslint-with-airbnb-style-guide-in-5-minutes-d7b4cc5707f8

> Where to call dotenv for environmental variables [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R5)  
> &emsp;https://stackoverflow.com/a/58697426

> Setup TypeScript [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-b55cdbef4907b7045f32cc5360d48d262cca5f94062e353089f189f4460039e0R1-R101)  
> &emsp;https://www.youtube.com/watch?v=1UcLoOD1lRM

> run TS immediately [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-7ae45ad102eab3b6d7e7896acd08c427a9b25b346470d7bc6507b6481575d519R7)  
> &emsp;https://www.npmjs.com/package/ts-node

> Send message in specific channel [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R10-R11)  
> &emsp;https://discordjs.guide/popular-topics/faq.html#how-do-i-send-a-message-to-a-specific-channel

> Execute task at specific time [[x]](https://github.com/JoJ3o/PlannerBot/commit/da69a84cfb467819710e9f77840c2b8d8a7c4d49#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R13)  
> &emsp;https://blog.abelotech.com/posts/nodejs-scheduler-cron-timeout-interval/#tasks-execution-at-specific-times

> Send message to multiple channels [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://stackoverflow.com/a/69332765

> Overwrite Airbnb turning off ForOf-statements (not used)  
> &emsp;https://stackoverflow.com/a/42237667

> Airbnb forEach instead of ForOf [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://github.com/airbnb/javascript#iterators-and-generators

> setInterval & clearInterval [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://www.w3schools.com/js/js_timing.asp

> setInterval vs recursive setTimeout function  
> &emsp;https://stackoverflow.com/a/26370124  
> &emsp;https://www.technicalfeeder.com/2021/06/recursive-settimeout-vs-setinterval/  
> &emsp;https://www.technicalfeeder.com/images/recursive-function-setTimeout-setInterval.png

> Call clearInterval from without the setInterval function [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://stackoverflow.com/a/16599921

> Execute the setInterval function without delay the first time [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R42)  
> &emsp;https://stackoverflow.com/a/6685414

> Custom emoji in message [[x]](https://github.com/JoJ3o/PlannerBot/commit/8b3fec9b0968e3a7cd39758e88ada2453c0dfa1d#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R34)  
> &emsp;https://github.com/Rapptz/discord.py/issues/390#issuecomment-259807906

**How did I apply my new knowledge?**  
Immediately into the project: [github link of pullrequest](https://github.com/JoJ3o/PlannerBot/pull/1)

**How did I transfer my new knowledge to my peers?**  
Practical showcase to the dev team and by sharing this document containing all my helpful learning sources I used + a link to the top-level implementation in our code for most of the used sources.

&copy;JoJ3o

## PlannerBot#02 - Learning Story
This page documents all my learning goals and sources for the specific User Story shown in the title.
It also shows the implementation of my learnings in the code of my current project, by clicking the "[x]" behind a topic, when available.
The implementation link leads to a specific commit and highlights the most relevant top-level code on the basis of the learning source.


Tip: Use Ctrl + Shift + Left-Click to open a link in a new tab (⌘-click for Mac)

**What knowledge is missing?**  
- Send message in a specific channel without the use of a command
- Use markdown syntax is automatic messages
- Execute something every day at a specific time
- Start and keep track of timers

**What have I learned?**
> Set up project [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R14)  
> &emsp;https://discordjs.guide/preparations/#installing-node-js  
> &emsp;https://discordjs.guide/creating-your-bot/

> Get Discord bot token [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R14)  
> &emsp;https://discordjs.guide/preparations/setting-up-a-bot-application.html#your-token

> Set up ESLint with airbnb [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-6884918dc8291219be508e05e28965b958c734def85324f3b53858ea4702090fR7)  
> &emsp;https://medium.com/@Tunmise/set-up-eslint-with-airbnb-style-guide-in-5-minutes-d7b4cc5707f8

> Where to call dotenv for environmental variables [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R1-R5)  
> &emsp;https://stackoverflow.com/a/58697426

> Setup TypeScript [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-b55cdbef4907b7045f32cc5360d48d262cca5f94062e353089f189f4460039e0R1-R101)  
> &emsp;https://www.youtube.com/watch?v=1UcLoOD1lRM

> run TS immediately [[x]](https://github.com/JoJ3o/PlannerBot/commit/e9c478a2cddc7ed5986b49a1e6f77304e9a71cc7#diff-7ae45ad102eab3b6d7e7896acd08c427a9b25b346470d7bc6507b6481575d519R7)  
> &emsp;https://www.npmjs.com/package/ts-node

> Send message in specific channel [[x]](https://github.com/JoJ3o/PlannerBot/commit/5f62b2bf10f751f2338af04dd2716cbd767f200b#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R10-R11)  
> &emsp;https://discordjs.guide/popular-topics/faq.html#how-do-i-send-a-message-to-a-specific-channel

> Execute task at specific time [[x]](https://github.com/JoJ3o/PlannerBot/commit/da69a84cfb467819710e9f77840c2b8d8a7c4d49#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R13)  
> &emsp;https://blog.abelotech.com/posts/nodejs-scheduler-cron-timeout-interval/#tasks-execution-at-specific-times

> Send message to multiple channels [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://stackoverflow.com/a/69332765

> Overwrite Airbnb turning off ForOf-statements (not used)  
> &emsp;https://stackoverflow.com/a/42237667

> Airbnb forEach instead of ForOf [[x]](https://github.com/JoJ3o/PlannerBot/commit/a28c8113a24ebe3080df074b2e1e30fc055727db#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R12)  
> &emsp;https://github.com/airbnb/javascript#iterators-and-generators

> setInterval & clearInterval [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://www.w3schools.com/js/js_timing.asp

> setInterval vs recursive setTimeout function  
> &emsp;https://stackoverflow.com/a/26370124  
> &emsp;https://www.technicalfeeder.com/2021/06/recursive-settimeout-vs-setinterval/  
> &emsp;https://www.technicalfeeder.com/images/recursive-function-setTimeout-setInterval.png

> Call clearInterval from without the setInterval function [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R43-R46)  
> &emsp;https://stackoverflow.com/a/16599921

> Execute the setInterval function without delay the first time [[x]](https://github.com/JoJ3o/PlannerBot/commit/aaf64d1cf43513c7dee4cc5afbca2a457f1aed2e#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R42)  
> &emsp;https://stackoverflow.com/a/6685414

> Custom emoji in message [[x]](https://github.com/JoJ3o/PlannerBot/commit/8b3fec9b0968e3a7cd39758e88ada2453c0dfa1d#diff-a2a171449d862fe29692ce031981047d7ab755ae7f84c707aef80701b3ea0c80R34)  
> &emsp;https://github.com/Rapptz/discord.py/issues/390#issuecomment-259807906

**How did I apply my new knowledge?**  
Immediately into the project: [github link of pullrequest](https://github.com/JoJ3o/PlannerBot/pull/1)

**How did I transfer my new knowledge to my peers?**  
Practical showcase to the dev team and by sharing this document containing all my helpful learning sources I used + a link to the top-level implementation in our code for most of the used sources.

&copy;JoJ3o