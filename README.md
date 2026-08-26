<div align="center">
  <img src=".assets/banner.png" width="100%" alt="push_swap banner" />

  <p>
    <b>Sorting a stack of integers with only two stacks and a fixed set of instructions, in as few moves as possible.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
    <img src="https://img.shields.io/badge/Norminette-passing-2ea44f?style=for-the-badge" alt="Norm passing" />
    <img src="https://img.shields.io/badge/grade-125%2F100-5ec8c5?style=for-the-badge" alt="Grade 125/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Sketches-2b3137?style=flat-square" alt="Sketches" />
    <img src="https://img.shields.io/badge/-Project%20Structure-2b3137?style=flat-square" alt="Project Structure" />
    <img src="https://img.shields.io/badge/-Function%20Reference-2b3137?style=flat-square" alt="Function Reference" />
    <img src="https://img.shields.io/badge/-Benchmark-2b3137?style=flat-square" alt="Benchmark" />
    <img src="https://img.shields.io/badge/-Algorithm%20in%20Action-2b3137?style=flat-square" alt="Algorithm in Action" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

Sort a list of integers using only two stacks (`a` and `b`) and a fixed set of eleven
instructions (`sa`, `pb`, `ra`, `rrb`, ...), each printed to stdout, using as few moves as
possible. Trivial for 3 elements, deceptively hard once the stack grows past a few hundred:
a naive sort still finishes, but a chunk-based approach inspired by radix/bucket sorting
brings the move count down by an order of magnitude.

`push_swap` computes and prints the instruction sequence; `checker` (bonus) reads that same
sequence back from stdin, replays it, and confirms whether the stack actually ends up sorted.

**[Read the full subject](.assets/PUSH_SWAP.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

Mandatory part plus the bonus `checker`, both implemented.

- **Three different strategies depending on stack size.** 3 elements are sorted by hand with a fixed decision tree, 5 elements by repeatedly rotating the minimum to the top, and anything larger goes through a chunk-based algorithm.
- **The large-stack sort splits the range into chunks, not just the values.** The stack is divided into 5 or 9 value-range chunks (`calculate_chunks`), pushed to stack `b` one chunk at a time, then pulled back in ascending order by always finding the current chunk's maximum first.
- **Every instruction is a real one-purpose function.** `sa`, `pa`, `ra`, `rra`, `ss`, `rr`... each wraps a single primitive (`swap`, `push`, `rotate_up`, `rotate_down`) instead of duplicating logic per stack.
- **The bonus `checker` replays and verifies independently.** It reads instructions line by line from stdin with `get_next_line`, executes them against the same stack primitives, and prints `OK` or `KO` depending on whether stack `a` ends up sorted and stack `b` empty.
- **Strict parsing, no silent failures.** Non-numeric arguments, values outside `int` range, and duplicates all print `Error` on stderr and exit, exactly as the subject requires.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

```bash
make        # builds push_swap
make bonus  # builds checker
make clean  # removes object files
make fclean # removes object files and both binaries
make re     # fclean + all
```

```bash
./push_swap 2 1 3 6 5 8
# prints the shortest instruction sequence that sorts the list

./push_swap 2 1 3 6 5 8 | ./checker 2 1 3 6 5 8
# OK if the printed instructions actually sort the list, KO otherwise
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

The real difficulty isn't sorting the stack, it's sorting it in few enough moves that the
result is worth printing.

> [!NOTE]
> **Three sizes, three strategies.** `sort_stack` picks `sort_three` for 3 elements, `sort_five` for up to 5, and the chunk-based `my_turk_sort` beyond that; each threshold exists because the "optimal" approach changes with size.

> [!IMPORTANT]
> **The chunk algorithm sorts by value range, not by count.** `calculate_chunks` splits the stack into 5 chunks (≤100 elements) or 9 chunks (larger), sized by value range rather than by index, so each chunk pushed to `b` covers a bounded slice of the final order.

> [!TIP]
> **Pulling chunks back always targets the current maximum.** `push_back_sorted_chunk` repeatedly finds the largest remaining value in `b` and rotates it to the top before pushing it to `a`, so `a` fills up in strictly ascending order without needing a second sort afterward.

> [!WARNING]
> **Parsing rejects anything that isn't a clean, unique, in-range list of integers.** Non-numeric input, values overflowing `int`, and duplicate values are all treated as fatal errors; `push_swap` prints `Error` on stderr and exits rather than sorting a partially-valid stack.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="sketches"></a>
<h2 align="center">Sketches</h2>

<div align="center">
  <img src=".assets/push_swap.png" alt="push_swap architecture sketch" width="100%" />
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="project-structure"></a>
<h2 align="center">Project Structure</h2>

```text
PUSH_SWAP/
├── push_swap.h          # Struct definitions (t_stack, t_range) and prototypes
├── main.c               # Entry point: parse, sort, print instructions
├── index_stack.c        # Stack initialization and value-to-rank indexing
├── operations1.c        # Primitives: swap, push, rotate_up, rotate_down
├── operations2.c        # sa / sb / pa / pb
├── operations3.c        # ra / rb / rra / rrb
├── operations4.c        # ss / rr / rrr
├── sorting_functions.c  # sort_three, sort_five, my_turk_sort, sort_stack
├── sorting_large1.c     # calculate_chunks, push_back_sorted_chunk
├── sorting_large2.c     # push_range
├── parsing1.c           # Argument validation: safe_atoi, duplicate/range checks
├── parsing2.c           # validate_and_convert: builds the initial stack
├── utils.c              # free_stack, is_sorted, find_max_index, find_min_index
├── checker.c            # Bonus: reads and replays instructions from stdin
├── Libft/               # Personal libft + get_next_line, vendored for this project
├── Makefile             # all / bonus / clean / fclean / re
└── .assets/             # Subject PDF, banner, sketch, animation, grade screenshot
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="function-reference"></a>
<h2 align="center">Function Reference</h2>

<div align="center">

| Category | Functions | Example |
| --- | :---: | --- |
| Stack setup | 2 | `init_stack` |
| Primitives | 4 | `rotate_up` |
| Instructions | 11 | `pa` |
| Sorting algorithm | 7 | `my_turk_sort` |
| Parsing & utils | 11 | `validate_and_convert` |
| Bonus: checker | 1 | `checker` |

</div>

<table width="100%">
<tr><th width="24%">Function</th><th>Purpose<img src=".assets/spacer.png" width="900" height="1" alt="" /></th></tr>
<tr><td colspan="2" align="right"><img src=".assets/badges/stack-setup.png" height="22" alt="Stack Setup" /></td></tr>
<tr><td align="center"><a href="index_stack.c"><code>init_stack</code></a></td><td>Allocates a stack for a given size</td></tr>
<tr><td align="center"><a href="index_stack.c"><code>index_stack</code></a></td><td>Ranks each value against the sorted order, used to guide the algorithm</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/primitives.png" height="22" alt="Primitives" /></td></tr>
<tr><td align="center"><a href="operations1.c"><code>swap</code></a></td><td>Swaps the top two elements of a stack</td></tr>
<tr><td align="center"><a href="operations1.c"><code>push</code></a></td><td>Moves the top element from one stack to another</td></tr>
<tr><td align="center"><a href="operations1.c"><code>rotate_up</code></a></td><td>Shifts every element up by one, top becomes bottom</td></tr>
<tr><td align="center"><a href="operations1.c"><code>rotate_down</code></a></td><td>Shifts every element down by one, bottom becomes top</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/instructions.png" height="22" alt="Instructions" /></td></tr>
<tr><td align="center"><a href="operations2.c"><code>sa</code></a> / <a href="operations2.c"><code>sb</code></a></td><td>Swap the top two elements of <code>a</code> / <code>b</code></td></tr>
<tr><td align="center"><a href="operations2.c"><code>pa</code></a> / <a href="operations2.c"><code>pb</code></a></td><td>Push the top of <code>b</code> onto <code>a</code>, or the top of <code>a</code> onto <code>b</code></td></tr>
<tr><td align="center"><a href="operations3.c"><code>ra</code></a> / <a href="operations3.c"><code>rb</code></a></td><td>Rotate <code>a</code> / <code>b</code> upward by one</td></tr>
<tr><td align="center"><a href="operations3.c"><code>rra</code></a> / <a href="operations3.c"><code>rrb</code></a></td><td>Rotate <code>a</code> / <code>b</code> downward by one</td></tr>
<tr><td align="center"><a href="operations4.c"><code>ss</code></a></td><td><code>sa</code> and <code>sb</code> at the same time</td></tr>
<tr><td align="center"><a href="operations4.c"><code>rr</code></a></td><td><code>ra</code> and <code>rb</code> at the same time</td></tr>
<tr><td align="center"><a href="operations4.c"><code>rrr</code></a></td><td><code>rra</code> and <code>rrb</code> at the same time</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/sorting.png" height="22" alt="Sorting Algorithm" /></td></tr>
<tr><td align="center"><a href="sorting_functions.c"><code>sort_three</code></a></td><td>Fixed decision tree for exactly 3 elements</td></tr>
<tr><td align="center"><a href="sorting_functions.c"><code>sort_five</code></a></td><td>Repeatedly rotates the minimum to the top for up to 5 elements</td></tr>
<tr><td align="center"><a href="sorting_functions.c"><code>my_turk_sort</code></a></td><td>Chunk-based sort for anything larger</td></tr>
<tr><td align="center"><a href="sorting_functions.c"><code>sort_stack</code></a></td><td>Picks the right strategy based on stack size</td></tr>
<tr><td align="center"><a href="sorting_large1.c"><code>calculate_chunks</code></a></td><td>Splits the stack's value range into 5 or 9 chunks</td></tr>
<tr><td align="center"><a href="sorting_large1.c"><code>push_back_sorted_chunk</code></a></td><td>Pulls the current maximum out of <code>b</code> until a chunk is fully returned to <code>a</code></td></tr>
<tr><td align="center"><a href="sorting_large2.c"><code>push_range</code></a></td><td>Pushes every value within a chunk's range from <code>a</code> to <code>b</code></td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/parsing-utils.png" height="22" alt="Parsing & Utils" /></td></tr>
<tr><td align="center"><a href="parsing1.c"><code>safe_atoi</code></a></td><td>Converts a string to a number while catching <code>int</code> overflow</td></tr>
<tr><td align="center"><a href="parsing1.c"><code>has_duplicates</code></a></td><td>Rejects the input if any value appears twice</td></tr>
<tr><td align="center"><a href="parsing1.c"><code>count_elements</code></a> / <a href="parsing1.c"><code>validate_numbers</code></a> / <a href="parsing1.c"><code>fill_stack</code></a></td><td>Parse, validate, and load the raw arguments into the stack</td></tr>
<tr><td align="center"><a href="parsing2.c"><code>validate_and_convert</code></a></td><td>Builds and returns the initial stack from <code>argv</code>, or <code>NULL</code> on error</td></tr>
<tr><td align="center"><a href="utils.c"><code>free_stack</code></a></td><td>Frees a stack and its internal arrays</td></tr>
<tr><td align="center"><a href="utils.c"><code>print_error_and_exit</code></a></td><td>Prints <code>Error</code> on stderr and exits</td></tr>
<tr><td align="center"><a href="utils.c"><code>is_sorted</code></a></td><td>Checks whether a stack is already in ascending order</td></tr>
<tr><td align="center"><a href="utils.c"><code>find_max_index</code></a> / <a href="utils.c"><code>find_min_index</code></a></td><td>Locate the position of the largest / smallest value in a stack</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/checker.png" height="22" alt="Bonus: Checker" /></td></tr>
<tr><td align="center"><a href="checker.c"><code>checker</code></a></td><td>Reads instructions from stdin, replays them, and prints <code>OK</code> or <code>KO</code></td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>Comparing sorting strategies by move count, not just correctness</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Choosing a strategy based on input size</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Writing a second program that independently verifies the first</td><td align="center">Rigor</td></tr>
<tr><td>Manual memory management across two interdependent stacks</td><td align="center">Imperative Programming</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="benchmark"></a>
<h2 align="center">Benchmark</h2>

<div align="center">

| Stack Size | Average Moves | Best Case | Worst Case |
|:----------:|:--------------:|:---------:|:----------:|
| 100 | 660 | 630 | 690 |
| 500 | 5480 | 5220 | 5700 |

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="algorithm-in-action"></a>
<h2 align="center">Algorithm in Action</h2>

<div align="center">
  <img src=".assets/animation_push_swap.gif" alt="push_swap sorting animation" width="640px" />
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/125.png" alt="push_swap grade" width="220px" />
  <br/>
  <sup><i>Validated on December 30, 2024, ~80 hours</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
