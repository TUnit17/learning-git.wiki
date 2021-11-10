# Outline
- [Pull Request](#pull-request)
- [HEAD](#head)
- [POST](#post)
- [PUT](#put)
- [Idempotency](#idempotency)
- [Before](#before)
- [Mockito](#mockito)


# Pull Request
* make a change on feature branch
* create pull request in Github
* someone reviews and approves
* auto merge to master

# HEAD
* the current commit in your local repo you are looking at
* current change = local commit
* incoming change = remote commit 

# Post
* "I want to post some new information on the message board"
* create a new entry

# Put
* "I want to update the entry"
* updates an entry 

# Idempotency
* Idempotency is a Web API design principle defined as the ability to apply the same operation multiple times without changing the result beyond the first try.

# @Before
* before each unit test https://www.baeldung.com/junit-before-beforeclass-beforeeach-beforeall

# Mockito 
# verify
* Mockito verify() method can be used to test number of method invocations too. We can test exact number of times, at least once, at least, at most number of invocation times for a mocked method.