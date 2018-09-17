what kind of relation? A reation like part-of?   SDRTuple(SDRSet(motor,SDRTuple(50.34,PS)),SDRSet(black,tires))
P
or a relation like a implies b?   SDRTuple(Implication,SDRSET(switch,on),SDRSet(light,on))

that's how they are represented, simply as a SDR that posesses internal structure. But only Implication (and in the future Inheritance, potentially) can be directly used by NAL inference rules
P
so for now these compositions are only for sensory encodings, but this is already quite useful. there can be compositions of dozens of items which can be compared and identified as a special case with a single SDR match
and that's where the benefit of ANSNA rely is. If more NAL reasoning will be required, it will be easy to add, the point of ANSNA is that complex structures can be meaningfully matched in regard to their similarity without demanding a million of inference steps.
imagine the system has learned the consequences for a composition like SDRSet(SDRSet(black,furry,animal),approaching)
for instance :   SDRSet(SDRSet(black,furry,animal),approaching)  =/>   SDRSet(cat,dead)
it could use the same implication, with SDRSet(SDRSet(green,furry,animal),SDRSet(slowly,approaching))
the result would suffer from a big confidence decay for green compared to black (as the SDR will be really different in that aspect), while (slowly,approaching) will fully match approaching in the one-directional SDR match.
so it is almost as if the (&,slowly,approaching) --> approaching comes for free, and the abduction that green --> black also but with a big penalty.