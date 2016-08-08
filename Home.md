Welcome to the pybuzz_calisthenics wiki! (the pybuzz manual I wish I had)

# Pybuzz

I'm assuming you know what a peer controller is, if not see [this page](peer_controllers) first. In essence each pybuzz machine instance is a scriptable peer controller. We have a total of 256 assignments possible at the same time per machine. These assignments can either be done by hand, or they can be scripted (even on the fly).

1. load a pybuzz machine.
2. add a UTrk  (V2)

As mentioned earlier you can assign controllers by hand or by script. By hand is useful for exploring in an interactive session, and it's a simple as this:

### Assignment by hand
[Assignment by hand](assignment_by_hand) takes up a lot of space, so click here if it interests you, or scroll down to see how to do it via a script.


### Scripted Assignment

```python
# contrary to good python practice, we will import all of the buzz module
from buzz import *

utrk1 = GetMachine("UTrk")
_note = 5
SetPeerCtrlTarget(0, utrk1, 1, _note)

```
if _SetPeerCtrlTarget_ was defined in Python its signature might look like this:

```python
def SetPeerCtrlTarget(assignment_index, machine_reference, section, parameter_index):
    '''
    assignment_index:  0 .. 256
    machine_reference: which machine to assign to, 
                       obtain by:     ref = GetMachine("DesiredMachineName")
    section:           Each machine has two sections, 0 = global, 1 = track
    parameter_index:   starting from 0 this index points at which parameter you which to control.
                       for example: using Utrk if you want to control a note, then you parameter_index = 5 
    '''
    ...
```

