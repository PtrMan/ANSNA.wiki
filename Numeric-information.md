Numeric information
===

What will really be beautiful is how effectively numeric information can be dealt with.
if the system had seen 50 and 100, assuming a numeric SDR encoder like HTM uses, 73.232 will naturally be seen more like 50 than like 100, and the derived conclusions will naturally get the confidence decay from the SDR-dissimilarity

so things like ´SDRTuple(car,SDRTuple(SDRSet(electric,motor),SDRSet(192,PS)),SDRSet(1.5,tons))´ will be no issue at all
to be seen as similar to:
´SDRTuple(car,SDRTuple(SDRSet(electric,motor),SDRSet(162,PS)),SDRSet(1.7,tons))´
or more similar to:
´SDRTuple(car,SDRTuple(SDRSet(diesel,motor),SDRSet(100,PS)),SDRSet(0.5,tons))´

and it's not because a compound term was piece by piece compared by a complicated unification procedure, but just because a bunch of about maybe not more than 2 dozens of bits from 2048, at the same indices, happen to be the same between the first two, while much less between the last and the first.