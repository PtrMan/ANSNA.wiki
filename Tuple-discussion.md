patham9
the reason why I didn't work out the backward derivation yet was that I didn't fully decide on the tuple representation yet
P
SDRTuple(SDRSet(green,light),on) should clearly also match a belief SDRTuple(light,on)  =/> c
agree?
"special case by SDR", the former is just a special case of the latter, it has all the 1-bits of the SDRTuple(light,on) plus some additional for the green property
the huge question:
representing (&/,a,b)   as SDRSet(a,Perm(b)) would mean that (&/,a,b) is seen as some kind of a (an a with a following b).

    representing it as SDRSet(Perm(a),b) would mean that (&/,a,b) is seen as some kind of b (an b with an a that comes before)

    representing it as SDRSet(Perm(a),Perm(Perm(b))) would mean that (&/,a,b) is neither a special case of a, nor of b.

patham9
only 2 or 3 can be right, but I haven't fully figured out yet which one.
P
I guess 3 is the safest.
because this way the concept (&/,a,b) gets a really own identity
and task (&/,a,b) won't be processed in b
I guess it's a matter of whether you want (&/,a,b) to cause predictions in b, based only on b considerations. I guess not, as b also exists anyway, it's like (&/,a,b) is on his own "level of abstraction".
let's go for 3 :)
patham9
no it's not at all celar
P
*clear
patham9
we have to consider more to find the answer here
P
in OpenNARS conjunctions like (&/,(&,a,b),c) were flattened to (&/,a,b,c)
while from attention perspective the former perspective had benefits, it had one key issue:
multiple detachment steps were necessary to get from (&/,(&/,a,b),c) to a!
(2)
GMpow2
what about handling it as a union with some kind of permutation terms
G
patham9
also not a way, I found something:
P
looks like we have no choice
patham9
SDRTuple(SDRTuple(a,b),c) <- we are not allowed to let that happen
P
no matter what option we choose
patham9
sequences can either have the form (without loss of generality regarding amount of elements)
(&/,a,(&/,b,(&/,c,d))) if we choose 1, SDRSet(a,Perm(b))
or
(&/,(&/,(&/,a,b),c),d)  if we choose 2, SDRSet(Perm(a),b)
P
because:

if SDRTuple(a,b):=SDRSet(a,Perm(b)):
SDRTuple(SDRTuple(a,b),c)          != SDRTuple(a,SDRTuple(b,c))
<=>
SDRSet(SDRTuple(a,b),Perm(c))      != SDRSet(a,Perm(SDRTuple(b,c)))
<=>
SDRSet(SDRSet(a,Perm(b)),Perm(c))  != SDRSet(a,Perm(SDRSet(b,Perm(c))))
<=>
SDRSet(a,Perm(b),Perm(c))          != SDRSet(a,Perm(SDRSet(b,Perm(c))))
<~>
SDRSet(a,Perm(b),Perm(c))          != SDRSet(a,Perm(b),Perm(Perm(c)))
^ we see that the temporal order gets lost, the information whether b or c came after a,
(analogical for SDRTuple(a,b):=SDRSet(Perm(a),b))

<~> ... equal except of bit collisions

patham9
but the left combination can happen too, and the order gets lost
P
what this means is that (&/,(&/,a,b),c) becomes (&/,a,(&|,b,c)) if SDRTuple(a,b):=SDRSet(a,Perm(b))
patham9
and that (&/,(&/,a,b),c) becomes (&/,(&|,a,b),c) if SDRTuple(a,b):=SDRSet(Perm(a),b)
P
patham9
let's go with SDRTuple(a,b):=SDRSet(a,Perm(b)):
P

(&/,(&/,a,b),(&/,c,d))
=
SDRTuple((&/,a,b),(&/,c,d))
=
SDRSet((&/,a,b),Perm((&/,c,d)))
~
SDRSet(SDRSet(a,Perm(b)),Perm(SDRSet(c,Perm(d))))
~
SDRSet(a,Perm(b),Perm(c),Perm(Perm(d)))
=
(&/,a,(&|,b,(&/,c,d)))
=
(&/,a,(&|,c,(&/,b,d)))

I mean

(&/,(&/,a,b),(&/,c,d))
=
SDRTuple((&/,a,b),(&/,c,d))
=
SDRSet((&/,a,b),Perm((&/,c,d)))
=
SDRSet(SDRSet(a,Perm(b)),Perm(SDRSet(c,Perm(d))))
~
SDRSet(a,Perm(b),Perm(c),Perm(Perm(d)))
=
(&/,a,(&|,b,(&/,c,d)))
=
(&/,a,(&|,c,(&/,b,d)))

patham9
what this shows is that the encoding is insufficient
P
not insufficent to encode a sequence of atomic SDR's, but insufficient to encode a sequence of compositions of SDR's
3 is insufficient too, the key is to use a different permutation for both arguments of the sequence.
see:

SDRTuple(a,b):=SDRSet(S(a),P(b)):

Example1:
(&/,(&/,a,b),(&/,c,d))
=
SDRTuple((&/,a,b),(&/,c,d))
=
SDRSet(S(&/,a,b),P((&/,c,d)))
=
SDRSet(S(SDRTuple(a,b)),P(SDRTuple(c,d)))
=
SDRSet(S(SDRSet(S(a),P(b))),P(SDRSet(S(c),P(d))))
~
R1 := SDRSet(S(S(a)),S(P(b)),P(S(c)),P(P(d)))

Example2:
(&/,a,(&/,b,(&/,c,d)))
=
SDRTuple(a,SDRTuple(b,SDRTuple(c,d)))
=
SDRTuple(a,SDRTuple(b,SDRSet(S(c),P(d))))
=
SDRTuple(a,SDRSet(S(b),P(SDRSet(S(c),P(d)))))
=
SDRSet(S(a),P(SDRSet(S(b),P(SDRSet(S(c),P(d))))))
~
SDRSet(S(a),P(S(b)),P(P(SDRSet(S(c),P(d)))))
~
SDRSet(S(a),P(S(b)),P(P(S(c))),P(P(P(d))))

patham9
so glad I found this
P
this almost ruined the game :)