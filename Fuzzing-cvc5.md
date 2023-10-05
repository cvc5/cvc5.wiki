# General Guidelines

We are very committed to making sure that the core usage model of cvc5 (i.e.,
its usage without experimental/research options enabled) is extremely robust.
At the same time, we are a small team and have to set priorities, including
prioritizing user bugs over fuzzer bugs.

For fuzzing bugs, we have the following guidelines:

1. Each fuzzer team may submit up to 3 bugs per week on the cvc5 issue tracker.
2. Please follow the guidelines below regarding the cvc5 configurations and options that can be used for fuzzing.
3. Suggestions for prioritizing bug reports:
   1. refutational soundness bugs (unsat instead of sat);
   2. solution soundness bugs (sat instead of unsat);
   3. model bugs (i.e. bad models);
   4. all other bugs.
4. Please make sure that submitted SMT-LIB files are as small as possible.  We recommend using a delta-debugger (such as [ddSMT](https://github.com/ddsmt/ddSMT)) if possible.
5. Please do your best to not submit duplicates and also double-check that bugs fail on the latest [nightly build](https://cvc5.github.io/downloads.html) of cvc5 before submitting.

This may take some effort on the fuzzing team's part in order to curate, retest, and submit the weekly bugs.  Issues take significant effort to investigate and fix, so this is a way that fuzzing efforts can help without overwhelming our developers.

# Configurations

In general, all cvc5 configurations can be used for fuzzing purposes. To achieve good throughput, a production build with assertions (`./configure.sh production --assertions`) is a good start. This configuration enables compiler optimizations but keeps all debug assertions. Configuring cvc5 with ASan/UBSan support (`--asan`/`--ubsan`) is a good way to find bugs related to memory management/undefined behavior.

**Note:** When using ASan, the build currently _must_ be configured with `--no-proofs` because there are known memory leaks when enabling proofs (tracked [here](https://github.com/cvc5/cvc5-projects/issues/65)).

**Note:** Before reporting performance bugs, please make sure that the problems persist with a production build. Non-production builds are not optimized for performance, so performance rarely matters except in particularly egregious cases. If you found such a bug, please explain why you think this should be fixed.

# Options

While cvc5 is used in production environments, it is also a research project. As such, we have several experimental options, with various limitations (especially when combined together), making them unsuitable for fuzzing at this point in time. Given our small team size, we do not have the capacity to address fuzzed bugs from experimental options in the foreseeable future, though we are working on improving the situation. Thus we will only address bug reports that combine an arbitrary number of _common options_ with **at most one** _regular option_. We list the common and the regular options below. For example we would accept `--check-models --incremental --ext-rew-prep` (two common options and a regular option) but would consider `--check-models --ackermann --ext-rew-prep` (one common option and two regular options) out of scope. Please note that not all of those combinations make sense but we would expect cvc5 to produce a meaningful error message in such cases.

## Common Options

- `--check-models`
- `--copyright`
- `--dag-thresh=N`
- `--force-logic=LOGIC`
- `--help`
- `--incremental`
- `--interactive`
- `--lang=LANG`
- `--output-lang=LANG`
- `--output=TAG`
- `--parse-only`
- `--preprocess-only`
- `--print-inst=MODE`
- `--print-success`
- `--produce-models`
- `--quiet`
- `--rlimit-per=N`
- `--rlimit=N`
- `--seed=N`
- `--show-config`
- `--stats`
- `--strict-parsing`
- `--tlimit-per=MS`
- `--tlimit=MS`
- `--verbose`
- `--verbosity=N`
- `--version`

## Regular Options

- `--ackermann`
- `--arith-brab`
- `--arith-rewrite-equalities`
- `--arrays-eager-index`
- `--bitblast=MODE`
- `--bitwise-eq`
- `--bool-to-bv=MODE`
- `--bv-print-consts-as-indexed-symbols`
- `--bv-sat-solver=MODE`
- `--bv-solver=MODE`
- `--bv-to-bool`
- `--cbqi`
- `--cbqi-all-conflict`
- `--cbqi-mode=MODE`
- `--cegis-sample=MODE`
- `--cegqi`
- `--cegqi-bv`
- `--cegqi-bv-ineq=MODE`
- `--cegqi-inf-int`
- `--cegqi-inf-real`
- `--cegqi-innermost`
- `--cegqi-midpoint`
- `--cegqi-nested-qe`
- `--check-abducts`
- `--check-interpols`
- `--check-proofs`
- `--check-synth-sol`
- `--check-unsat-cores`
- `--decision=MODE`
- `--dt-share-sel`
- `--dump-difficulty`
- `--dump-instantiations`
- `--dump-models`
- `--dump-proofs`
- `--dump-unsat-cores`
- `--e-matching`
- `--elim-taut-quant`
- `--enum-inst`
- `--enum-inst-interleave`
- `--enum-inst-limit=N`
- `--enum-inst-sum`
- `--ext-rew-prep=MODE`
- `--ext-rewrite-quant`
- `--finite-model-find`
- `--fmf-bound`
- `--fmf-fun`
- `--fmf-fun-rlv`
- `--fmf-type-completion-thresh=N`
- `--full-saturate-quant`
- `--global-declarations`
- `--ho-elim`
- `--ho-elim-store-ax`
- `--inst-max-rounds=N`
- `--inst-no-entail`
- `--inst-when=MODE`
- `--interactive`
- `--ite-lift-quant=MODE`
- `--learned-rewrite`
- `--macros-quant`
- `--macros-quant-mode=MODE`
- `--mbqi-one-inst-per-round`
- `--miniscope-quant=MODE`
- `--model-cores=MODE`
- `--model-u-print=MODE`
- `--multi-trigger-cache`
- `--multi-trigger-linear`
- `--multi-trigger-priority`
- `--multi-trigger-when-single`
- `--nl-cov`
- `--nl-cov-linear-model=MODE`
- `--nl-ext-factor`
- `--nl-ext-rewrite`
- `--nl-ext-tf-tplanes`
- `--nl-ext-tplanes`
- `--nl-ext-tplanes-interleave`
- `--nl-ext=MODE`
- `--pre-skolem-quant=MODE`
- `--prenex-quant-user`
- `--prenex-quant=MODE`
- `--print-inst-full`
- `--print-unsat-cores-full`
- `--produce-abducts`
- `--produce-assertions`
- `--produce-assignments`
- `--produce-difficulty`
- `--produce-interpolants`
- `--produce-learned-literals`
- `--produce-proofs`
- `--produce-unsat-assumptions`
- `--produce-unsat-cores`
- `--proof-format-mode=MODE`
- `--proof-granularity=MODE`
- `--quant-alpha-equiv`
- `--quant-dsplit=MODE`
- `--re-elim=MODE`
- `--relevant-triggers`
- `--sat-random-seed=N`
- `--sets-ext`
- `--simplification=MODE`
- `--solve-bv-as-int=MODE`
- `--solve-int-as-bv=N`
- `--solve-real-as-int`
- `--sort-inference`
- `--static-learning`
- `--stats-every-query`
- `--strings-check-entail-len`
- `--strings-deq-ext`
- `--strings-eager-eval`
- `--strings-eager-len-re`
- `--strings-eager-solver`
- `--strings-exp`
- `--strings-fmf`
- `--strings-lazy-pp`
- `--strings-mbr`
- `--strings-process-loop-mode=MODE`
- `--strings-regexp-inclusion`
- `--sygus-abort-size`
- `--sygus-abort-size=N`
- `--sygus-add-const-grammar`
- `--sygus-core-connective`
- `--sygus-enum=MODE`
- `--sygus-eval-unfold=MODE`
- `--sygus-fair=MODE`
- `--sygus-grammar-cons=MODE`
- `--sygus-inst`
- `--sygus-inv-templ=MODE`
- `--sygus-min-grammar`
- `--sygus-out=MODE`
- `--sygus-pbe`
- `--sygus-repair-const`
- `--sygus-rewriter=MODE`
- `--sygus-si-abort`
- `--sygus-si-rcons=MODE`
- `--sygus-si=MODE`
- `--sygus-simple-sym-break=MODE`
- `--sygus-stream`
- `--sygus-sym-break-pbe`
- `--sygus-unif-pi=MODE`
- `--sygus-verify-timeout=N`
- `--term-db-mode=MODE`
- `--trigger-sel=MODE`
- `--uf-lazy-ll`
- `--uf-ss-abort-card=N`
- `--uf-ss-fair`
- `--uf-ss=MODE`
- `--unconstrained-simp`
- `--user-pat=MODE`
- `--var-elim-quant`
- `--var-ineq-elim-quant`

