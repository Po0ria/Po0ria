# Hi, I’m Pooria Taheri

I’m a PhD candidate in Computer Science and Engineering at the University of Notre Dame. I study what limits the speed of LLM inference, especially when a GPU spends more time moving data than computing the next token.

## [Timeloop-Quant](https://github.com/Intelligent-Microsystems-Lab/timeloop-quant)

I extended [Timeloop](https://github.com/NVlabs/timeloop) to model different bit widths for inputs, weights, and outputs. If we halve the bit width of the weights while keeping activations unchanged, how much buffer space and data movement do we actually save?

## Selected research

- **Long-context LLM inference · DATE 2027, accepted extended abstract** — As the KV cache grows, less high-bandwidth memory is available for weights. I modeled how placing high-bandwidth flash beside or behind HBM affects decoding latency and energy use.
- **[Ruby · ISPASS 2022](https://d1qx31qr3h6wln.cloudfront.net/publications/ISPASS_2022_Ruby.pdf)** — My co-authors and I studied how allowing partially filled tiles can improve accelerator utilization when tensor dimensions don’t divide evenly.

I’m looking for full-time roles in **inference optimization, performance modeling, and computer architecture** starting summer 2027.

[Google Scholar](https://scholar.google.com/citations?user=gLANxDIAAAAJ) · [LinkedIn](https://www.linkedin.com/in/pooria-taheri/)
