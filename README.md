# AbductionBench website

Project page for **AbductionBench: Benchmarking Abductive Reasoning in Large Language Models** ([arXiv:2611.10705](https://arxiv.org/abs/2611.10705)).

AbductionBench brings 27 abductive reasoning datasets into one evaluation protocol, covering hypothesis generation and selection, ten application domains, and static, passive and interactive evidence delivery. It evaluates eight LLMs and the non-LLM Jev decision system on final answers, reasoning traces and multi-turn episodes.

- Website: https://abduction-bench.github.io/
- Paper: https://arxiv.org/abs/2611.10705
- Code: https://github.com/mnsalimi/abductionBench

## Editing the site

The site is plain HTML with no build step, served by GitHub Pages.

| File | Contents |
|---|---|
| `index.html` | the page, its styles and its scripts |
| `assets/results.js` | Table 1 results (generated from `main_table.tex` in the code repo) |
| `assets/fig1.png`, `assets/fig4.png` | figures cropped from the paper |

To preview locally, run `python -m http.server` in this folder and open http://localhost:8000.

## Citation

```bibtex
@article{salimi2026abductionbench,
  title   = {AbductionBench: Benchmarking Abductive Reasoning in Large Language Models},
  author  = {Salimi, Moein and Qeysarbeigi, Amir and Hosseini Mohtasham, Babak and Doagoye Tehrani, Faraz and Naieni, Mahdi and Sartipi, Hanieh and Nouri, Ali and Aghakasiri, Amin and Khayatzade Mahani, Reyhane and Jafari Siavoshani, Mahdi and Rohban, Mohammad Hossein},
  journal = {arXiv preprint arXiv:2611.10705},
  year    = {2026}
}
```
