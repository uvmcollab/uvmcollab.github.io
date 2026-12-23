---
icon: lucide/rocket
---

# Essentials

This space is dedicated to **essential** thing to remember when 
developing and writing SystemVerilog/UVM code.


## Quotes

!!! quote "Brian Kernighan - *Elements of Programming Style* - 1994"

    *Everyone knows debugging is twice as hard as writing a program
    in the first place.*

## Tips

!!! tip "Miguel Aleman - *The Verification Mindset* - 2026"

    *The RTL is one possible implementation of the specification. The specification is the absolute truth. Reversing that order is like building a building and then writing the blueprints based on what was built—it works until someone asks why*.

    -  **Trust is good; verification is better**
    -  **I think, therefore I verify**


## Why Do We Verify?

When students finish writing the Verilog code for their first processor, they typically run a simulation, inspect a few waveforms, and confidently conclude: "It works."

While understandable, this conclusion is almost always premature. What they have demonstrated is that their design behaves as expected under the specific conditions they chose to test.

This brings us to the fundamental question at the heart of hardware verification: How can we be confident that a design behaves correctly under all relevant conditions?

Answering this question is precisely what hardware verification aims to accomplish. To appreciate why verification requires such significant effort, we must first understand the consequences of getting a design wrong.

# The Cost of a Hardware Bug

In software development, a bug discovered after a product's release can often be fixed with a software update. Users simply download a patch, and the issue is resolved.

However, the situation is fundamentally different for hardware implemented as an Application-Specific Integrated Circuit (ASIC). Once a design reaches tape-out and is sent for fabrication, its logic is physically implemented in silicon and cannot be modified through a conventional software update.

If a functional bug is discovered in the manufactured chip, correcting it typically requires revising the design, producing a new set of photomasks, and fabricating a new version of the chip.

