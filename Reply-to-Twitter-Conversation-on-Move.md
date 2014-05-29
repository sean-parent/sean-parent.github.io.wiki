1) Move is inherently an unsafe operation - it violates object invariants and that's okay. The only operations you can rely on, in general, after a move is assign-to, and destruct.

2) std::move is inefficient - to illustrate I showed a destructive move, which does gain up to about a 15% performance advantage over the existing std::move.

The disagreement with Eric was over the semantics of (1) - should the requirements of move() be allowed to violate the invariants of the class, leaving the moved from object in a partially formed state (see EoP for definition). Or must move() leave the invariants intact (somewhat a semantic argument over invariants, which I define to mean "valid representation of a value" - if you view my defintion as "weakening" the invariants, you still have to define how far they can be relaxed - the algorithmic requirment is "you must be able to assign to and destruct the moved from object."

Regarding (2): I do not advocate for a destructive move, because it would add a fair amount of complexity to the language, even in the simplest form I can imagine, for a marginal win. I would rather see any complexity added to the language go toward lighting up the rest of the machine (SIMD and GPGPU support). See my 2012 C++ now talk. The point of about std::move() was to illustrate what an efficient basis operation is. That said, I do think we could have had a destructive-move in C++11 instead of r-value references and would have been generally better off for it. The only change to the language would have been specifying when RVO was required, and allowing the lifetime of an object to be explicitly ended with move(). But that ship has long since sailed.

Regarding N4034: Crash on double destruction is okay - as I've said, move is inherently unsafe. I see no possible way that it can be entirely safe _and_ efficient (though I think we could do better than N4034).

Sean