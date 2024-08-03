Welcome to the test-practice wiki!

# Rails Conf 2013 The Magic Tricks of Testing by Sandi Metz notes

## Unit Tests: Goals
1. Thorough
2. Stable
3. Fast
4. Few

## Focus on messages

                        __________________
 Incoming ------------>  | Object Under Test |  -----------> Outgoing
                         
                       -------------------
                       
                                   |
                                   |
                                  \ /
                              Sent to self

## Messages Types:
### QUERY: return something /change nothing
* test **incoming** query message by making assertions about what they send back
* test the interface (not the implementation)
* do not test private methods (Do not make assertions about their result nor expect to send them **send to self**
* do not test **outgoing** query messages
### COMMAND: return nothing/ change something
* test **incoming** command messages by making assertions about direct public side effects
* Receiver of incoming message has sole responsibility for asserting the result direct public side effects
* do not test private methods (Do not make assertions about their result nor expect to send them **send to self**
* expect to send **outgoing** command messages

ENSURE TEST DOUBLES STAY IN SYNC WITH THE API


## Be a minimalist
* Use good judgement
* Test Everything once
* Test the interface
* Trust collaborators
* Insist on simplicity