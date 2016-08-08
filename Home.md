Welcome to the pybuzz_calisthenics wiki! (the pybuzz manual I wish I had - most of this content is not coherent)

# Pybuzz

> warning before you start: when buzz is playing and a script is running , don't add / remove machines or samples. (Even if the scripts don't reference them directly. buzz will crash)


I'm assuming you know what a peer controller is, if not see [this page](peer_controllers) first. In essence each pybuzz machine instance is a scriptable peer controller. We have a total of 256 assignments possible at the same time per machine. These assignments can either be done by hand, or they can be scripted (even on the fly).

1. load a pybuzz machine.
2. add a UTrk  (V2)

As mentioned earlier you can assign controllers by hand or by script. By hand is useful for exploring in an interactive session, and it's a simple as this:

### Assignment by hand
[Assignment by hand](assignment_by_hand) takes up a lot of space due to images, so click the link if it interests you, but you're probably going to want to skip it for now and use the scripting method instead (that's after-all the point of pubuzz).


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
    section:           Each machine has two sections, 1 = global, 2 = track
    parameter_index:   starting from 0 this index points at which parameter you which to control.
                       for example: using Utrk if you want to control a note, then you parameter_index = 5 
    '''
    ...
```

### Sending peer control changes

_SendPeerCtrlChange_ takes 3 arguments: `assignment_index, track, parameter_value)`.

Assignment index refers to the assignment made by hand or by the  script using SetPeerCtrlTarget, simply means "where am i sending this command to". The track is `1` if you are working with global parameters, and is `2` if you are working with a track (ie those things which are to the right of the Global parameters), and you can send the command change to any of the available tracks.

### Abstractions

The above is simply, but deceptively powerful. It allows for nice abstractions and consequently new expressive approaches. For example I made a small UTRK interface..

```python
# need random to do anything useful :)

import sys
sys.path.append(r'C:\Python24\Lib')  # import from local 2.4 version

import random
from buzz import *

def utrk_mixin(SPCC):

    def utrk9p(trk=0, offset=None, note=None, smp=None, vol=None, pan=None, p1=None, p1val=None, p2=None, p2val=None):
        ''' 
        UTRK communication function, expects assignments of:

            [offset, note, sample, vol, pan, param1, param1_val, param2, param_val]
            ....     ...   ..      ..   ..   ..      ....        ..      ....

        '''
        for assignment_idx, param in enumerate([offset, note, smp, vol, pan, p1, p1val, p2, p2val]):
            if not (param is None): 
                SPCC(assignment_idx, trk, param)

    return utrk9p

utrk9p = utrk_mixin(SendPeerCtrlChange)

# on some tick

def OnTick():

    global trigger,tick,tpb
    if (trigger != NOTE_NO):

        # Example 1
        trigger_explicits = [0, 2, 4, 6, 8, 10, 12, 14]
        if (tick in trigger_explicits):

            trk = random_choice([0,1,2,3])
            wave_idx = 0
            # trigger randomly on tracks 0..3, with sample 0, note 65 (c-5)
            utrk9p(trk=trk, note=65, smp=wave_idx)   

        tick += 1

# .....
```
and auto assignmen and renaming:

```python
def assign_utrk9(name, start_index):
    utrk1 = GetMachine(name)
    params = [
        'offset', 3, 
        'note', 5,
        'smp', 6,
        'vol', 7,
        'pan', 8,
        'p1', 9,
        'p1v', 10,
        'p2', 11,
        'p2v',12
    ]
    params = format_params(params)
    for idx, (k, v) in enumerate(params):
        peerCtrlIndex = idx + start_index
        SetPeerCtrlTarget(peerCtrlIndex, utrk1, 2, v)
        SetPeerCtrlName(peerCtrlIndex, k)
        print(idx, k, v)
```