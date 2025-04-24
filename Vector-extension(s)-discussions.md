Goals (We-want statements):

- We want vector extensions using a separate set of registers.
- We want these separate registers to also be the primary places where floating point operations happen.
- We want to allow implementing scalar floating point operations without having to worry too much about vector operations.
- We want few vector extensions, not one for every vector length.


Open questions:
- 2reg or 3reg
  - current preference for 3reg
- separate scalar floating point extension, or "vector" FP with vlen=1/mask=0b1 ?
- vreg count
  - either 16, (optionally) compatible with REX for 32 (current preference)
  - or 8, (optionally) compatible with REX for 16
- vlen CR
  - minimum requirements? If yes, depending on what?
  - fixed? modifiable?
- mask registers
  - count: 4 at least, maybe up to 8 (3 bits encoding space or 2 bits encoding)
  - fixed masked? (e.g. full width)
  - prefix?
  - only on some subset of instructions? (definitely load,store,mov)
  - reuse base registers from the upper half (e.g. 13-16)
  - use vector registers
  - use dedicated, separate registers
- support element sizes
  - for integers, whatever matches available size extensions
  - for floats, probably separate extensions for 32bit and 64bit, maybe one for 16bit as well.
  - Maybe other non-power-of-2-bytes sizes? Grape is generally negative on this.
