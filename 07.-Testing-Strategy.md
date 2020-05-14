The testing strategy in this project differs from other software development testing in terms of game development requiring a lot of detailed and continuous quality assurance. (Guru99, 2020). With the large project scope, testing needs to be executed in a thoughtful manner. This is also because game features require a lot of development time spent not only on the user experience but also on the optimization of memory and processor usage. This also means that testing documentation needs to be revisited and updated to carry out successful testing.

## Unit Testing
A Unit test is about testing unit of functionality in an isolated environment. In case of unit testing the term isolated means with all dependencies mocked up, which means that the test works in a test specific environment where only one execution path is possible. (Mindra, 2014)

Within this project the Unity Test Framework (UTF) will be used alongside the Arrange Act Assert (AAA) methodology to create unit tests. The UTF is based off the widely used NUnit library and enables users to test their code in both Edit Mode and Play Mode (Unity Technologies, 2019).

As far as execution goes, only important units of functionality will be tested to limit the total time testing the game. Therefore the Definition of Done (6.2) states that all unit tests have to pass. If they do not, the review will not be accepted. As mentioned before all unit tests use the AAA methodology and with that in mind a test can be created:

**Arrange**: Set up an isolated environment with all the necessary elements.

**Act**: Execute the unit of functionality that you want to test.

**Assert**: Check if the result matches your hypothesis.

## Play Testing
The goal of this testing strategy is to spot any bugs and undesired behaviour in terms of what the player would experience during gameplay (Testbyte, 2019). Playtesting will be conducted as soon as the first playable version is finished and after that throughout the entire development cycle of the game.

Playtesting will be carried out by the members of the project team within Unity’s Test Play feature. This is done by both playtesting the entire game as well as specific features. Following a specific scenario enables the team to track and reproduce any issues that might come up during playtesting. When bugs or inconsistencies are found, they will be reported and discussed in the team. Bugs are then fixed accordingly during the next sprint.

