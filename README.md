# 🛠️ Compiler Design Lab — Sriram M

**Student:** Sriram M  
**Subject:** Compiler Design Lab  
**Languages Used:** C, Python (Flex/Bison for Experiment 1)

---

## 📋 Table of Contents

| # | Experiment | Topic | Language |
|---|-----------|-------|----------|
| 1 | [Experiment 1](#experiment-1--six-phase-compiler-using-flex--bison) | Six-Phase Compiler using Flex & Bison | C (Flex/Bison) |
| 2 | [Experiment 2](#experiment-2--regular-expression-to-nfa) | Regular Expression to NFA (Thompson's Construction) | C |
| 3 | [Experiment 3](#experiment-3--nfa-to-dfa-conversion) | NFA to DFA Conversion (Subset Construction) | C |
| 4 | [Experiment 4](#experiment-4--left-recursion-removal--left-factoring) | Left Recursion Removal & Left Factoring | Python |
| 5 | [Experiment 5](#experiment-5--first-and-follow-sets) | FIRST and FOLLOW Sets Computation | Python |
| 6 | [Experiment 6](#experiment-6--ll1-predictive-parsing) | LL(1) Predictive Parsing | C |
| 7 | [Experiment 7](#experiment-7--shift-reduce-parsing) | Shift-Reduce Parsing | Python |
| 8 | [Experiment 8](#experiment-8--operator-grammar-check) | Operator Grammar Check (Leading & Trailing) | Python |
| 9 | [Experiment 9](#experiment-9--lr0-item-sets) | LR(0) Item Sets Construction | Python |
| 10 | [Experiment 10](#experiment-10--infix-to-postfix--prefix-conversion) | Infix to Postfix & Prefix Conversion | Python |
| 11 | [Experiment 11](#experiment-11--three-address-code-quadruple-triple-indirect-triple) | Three Address Code (Quadruple, Triple, Indirect Triple) | Python |
| 12 | [Experiment 12](#experiment-12--simple-code-generator) | Simple Code Generator | Python |
| 13 | [Experiment 13](#experiment-13--dag-construction) | DAG (Directed Acyclic Graph) Construction | Python |
| 14 | [Experiment 14](#experiment-14--dataflow-analysis) | Dataflow Analysis | Python |
| 15 | [Experiment 15](#experiment-15--stack-storage-allocation) | Stack Storage Allocation | Python |

---

## ⚙️ Setup Instructions

### For C Programs (Experiments 2, 3, 6)
```bash
gcc filename.c -o output
./output
```

### For Experiment 1 (Flex + Bison)
```bash
# Install tools (run once)
sudo apt update && sudo apt install flex bison -y

# Compile
yacc -d simple.y
flex simple.l
gcc y.tab.c lex.yy.c -o compiler -lfl

# Run
./compiler
```

### For Python Experiments (4, 5, 7–15)
```bash
python3 filename.py
```

---

## 🔬 Experiments

---

### Experiment 1 — Six-Phase Compiler using Flex & Bison

**Aim:** To implement all six phases of a compiler for a simple language using Flex (lexer) and Bison (parser).

**Description:**  
This experiment implements a mini-compiler that processes a simple C-like language and demonstrates all major compilation phases:

1. **Lexical Analysis** — Tokenizes keywords, identifiers, integers, operators, and delimiters using Flex rules
2. **Syntax Analysis** — Validates grammar using a YACC-generated parser
3. **Semantic Analysis** — Checks for undeclared variables using a symbol table
4. **Intermediate Code Generation** — Generates three-address code using temporary variables (t0, t1, ...)
5. **Code Optimization** — Applies constant folding
6. **Target Code Generation** — Emits simple assembly-like instructions

**Files:** `simple.l`, `simple.y`

**How to Run:**
```bash
yacc -d simple.y
flex simple.l
gcc y.tab.c lex.yy.c -o compiler -lfl
./compiler
```

**Sample Input:**
```
int a;
int b;
int c;
c = a + b * 3;
```

**Expected Output:**
```
========== 1. LEXICAL ANALYSIS ==========
KEYWORD int
IDENTIFIER a
...
========== 2. SYNTAX ANALYSIS ==========
Syntax is valid

========== 3. SEMANTIC ANALYSIS ==========
Semantic checks passed

========== 4. INTERMEDIATE CODE ==========
t0 = b * 3
t1 = a + t0
c = t1

========== 5. OPTIMIZATION ==========
Constant folding applied

========== 6. TARGET CODE ==========
MOV R1, result
```

---

### Experiment 2 — Regular Expression to NFA

**Aim:** To convert a Regular Expression in postfix notation to an NFA using Thompson's Construction algorithm.

**Description:**  
Given a postfix regular expression, the program constructs an NFA by handling:
- Single character transitions → creates a 2-state NFA
- Concatenation (`.`) → connects two NFAs via epsilon transition
- Union (`|`) → creates a new start/end state with epsilon branches to both NFAs
- Kleene Star (`*`) → adds epsilon loops for zero or more repetitions

**File:** `re_to_nfa.c`

**How to Run:**
```bash
gcc re_to_nfa.c -o re_to_nfa
./re_to_nfa
# Input postfix RE, e.g.: ab.c|
```

**Sample Input:** `ab|c.`  
**Sample Output:**
```
q0 --a--> q1
q2 --b--> q3
q4 --e--> q0
q4 --e--> q2
...
```

---

### Experiment 3 — NFA to DFA Conversion

**Aim:** To convert a Non-Deterministic Finite Automaton (NFA) to a Deterministic Finite Automaton (DFA) using the Subset Construction algorithm.

**Description:**  
- Reads NFA transitions from user input
- Computes the set of NFA states reachable on each input symbol
- Each unique set of NFA states becomes a single DFA state
- Builds and prints the complete DFA transition table

**File:** `nfa_to_dfa.c`

**How to Run:**
```bash
gcc nfa_to_dfa.c -o nfa_to_dfa
./nfa_to_dfa
```

**Sample Output:**
```
DFA TRANSITION TABLE
State   Input 0   Input 1
D0      D1        -
D1      D2        D1
```

---

### Experiment 4 — Left Recursion Removal & Left Factoring

**Aim:** To eliminate left recursion and apply left factoring to a context-free grammar, making it suitable for top-down parsing.

**Description:**  
- **Left Recursion Removal:** Transforms direct left-recursive rules (e.g., `E → E + T`) into right-recursive form by introducing a new non-terminal with a prime suffix (e.g., `E'`)
- **Left Factoring:** Extracts the common prefix from alternatives into a new production

**Files:** `left_recursion.py`, `left_factoring.py`, `grammar_input.txt`

**Grammar Format (`grammar_input.txt`):**
```
E -> E + T | T
T -> T * F | F
F -> ( E ) | id
```
*(Use `#` for epsilon, `->` for production arrow, `|` for alternatives)*

**How to Run:**
```bash
python3 left_recursion.py
python3 left_factoring.py
```

**Sample Output (Left Recursion Removal):**
```
E  -> T E'
E' -> + T E' | #
T  -> F T'
T' -> * F T' | #
F  -> ( E ) | id
```

---

### Experiment 5 — FIRST and FOLLOW Sets

**Aim:** To compute FIRST and FOLLOW sets for all non-terminals of a context-free grammar.

**Description:**  
- **FIRST(A):** The set of terminals that can appear as the first symbol of any string derived from A (includes `#` if A can derive epsilon)
- **FOLLOW(A):** The set of terminals that can appear immediately to the right of A in any sentential form (includes `$` for the start symbol)
- Uses iterative fixed-point computation until sets stabilize

**Files:** `first_follow.py`, `grammar_input.txt`

**How to Run:**
```bash
python3 first_follow.py
```

**Sample Output:**
```
FIRST Sets:
E : {'(', 'id'}
T : {'(', 'id'}
F : {'(', 'id'}

FOLLOW Sets:
E : {'$', ')'}
T : {'$', ')', '+'}
F : {'$', ')', '+', '*'}
```

---

### Experiment 6 — LL(1) Predictive Parsing

**Aim:** To construct and demonstrate an LL(1) predictive parser for a simple arithmetic expression grammar.

**Description:**  
The program walks through all required steps to build an LL(1) parser:
1. Shows the original ambiguous grammar
2. Converts to an unambiguous grammar
3. Removes left recursion
4. Computes FIRST sets for all non-terminals
5. Computes FOLLOW sets for all non-terminals
6. States that the LL(1) predictive parsing table can be constructed

**File:** `ll_1.c`

**How to Run:**
```bash
gcc ll_1.c -o ll_1
./ll_1
```

---

### Experiment 7 — Shift-Reduce Parsing

**Aim:** To implement a bottom-up shift-reduce parser for a simple arithmetic grammar.

**Description:**  
The parser processes an input string using two operations:
- **Shift:** Push the next input symbol onto the stack
- **Reduce:** Replace a recognized handle on the stack with its non-terminal

Supported reductions:
- `id → E`
- `E + E → E`
- `E * E → E`
- `(E) → E`

Prints each step: stack contents, remaining input, and action taken.

**Files:** `shift reduce parsing.py`, `input.txt`

**How to Run:**
```bash
python3 "shift reduce parsing.py"
```

**Sample Input (`input.txt`):** `id+id`

**Sample Output:**
```
STACK     INPUT   ACTION
i         d+id    Shift
id        +id     Shift
E         +id     Reduce: E -> id
...
String Accepted ✅
```

---

### Experiment 8 — Operator Grammar Check

**Aim:** To check whether a given grammar qualifies as an Operator Grammar using the leading and trailing conditions.

**Description:**  
A grammar is an **Operator Grammar** if and only if:
1. No production rule has epsilon (ε) on the right-hand side
2. No production rule has two consecutive non-terminals on the right-hand side

The program reads productions interactively and checks both conditions.

**File:** `leading_trailing.py`

**How to Run:**
```bash
python3 leading_trailing.py
```

**Sample Input:**
```
Enter number of productions: 3
E->E+T
E->T
T->id
```

**Sample Output:**
```
The grammar is an Operator Grammar
```

---

### Experiment 9 — LR(0) Item Sets

**Aim:** To construct the canonical collection of LR(0) items for a given context-free grammar.

**Description:**  
- Augments the grammar by adding a new start production `S' → S`
- **Closure:** Expands an item set by adding items for all productions of symbols after the dot
- **GOTO:** Computes the next item set by advancing the dot over a given symbol
- Builds all LR(0) item sets (I₀, I₁, I₂, ...) that form the basis of an LR(0) parser

**Files:** `LR0.py`, `grammar.txt`

**Grammar Format (`grammar.txt`):**
```
E->E+T
E->T
T->T*F
F->(E)
F->i
0
```
*(Terminate input with `0`)*

**How to Run:**
```bash
python3 LR0.py
```

**Sample Output:**
```
Augmented Grammar:
E'->E
E->E+T
...
THE SET OF LR(0) ITEMS:
I 0
E'->.E
E->.E+T
...
```

---

### Experiment 10 — Infix to Postfix & Prefix Conversion

**Aim:** To convert arithmetic expressions between infix, postfix, and prefix forms as intermediate representations.

**Description:**  
- **`intermediate_code.py`** — Converts an infix expression to postfix using a stack and operator precedence rules
- **`postfix_to_prefix.py`** — Converts a postfix expression to prefix by processing operands and operators in reverse

Supported operators: `+`, `-`, `*`, `/`, `^` (with correct precedence)

**Files:** `intermediate_code.py`, `postfix_to_prefix.py`, `input.txt`

**How to Run:**
```bash
python3 intermediate_code.py    # Reads from input.txt: (A+B)*C-D/E
python3 postfix_to_prefix.py    # Reads postfix from input.txt
```

**Sample Output:**
```
Infix Expression: (A+B)*C-D/E
Postfix Expression: AB+C*DE/-
```

---

### Experiment 11 — Three Address Code, Quadruple, Triple, Indirect Triple

**Aim:** To generate three-address code from an arithmetic expression and represent it in Quadruple, Triple, and Indirect Triple formats.

**Description:**  
- **Three Address Code (TAC):** Decomposes an expression into instructions with at most one operator, using temporary variables (t1, t2, ...)
- **Quadruple:** Stores each instruction as `(op, arg1, arg2, result)` — a 4-field tuple
- **Triple:** Stores as `(op, arg1, arg2)` — the result is implied by the statement's position index
- **Indirect Triple:** An index array pointing to triple entries — allows instruction reordering without modifying the triple table

**File:** `Quad_triple.py`

**How to Run:**
```bash
python3 Quad_triple.py
# Enter expression, e.g.: a+b*c
```

**Sample Output:**
```
Three Address Code:
t1 = b * c
t2 = a + t1

Quadruple Representation:
Op    Arg1  Arg2  Result
*     b     c     t1
+     a     t1    t2

Triple Representation:
Index  Op  Arg1  Arg2
0      *   b     c
1      +   a     t1

Indirect Triple Representation:
Pointer -> Triple Index
0 -> 0
1 -> 1
```

---

### Experiment 12 — Simple Code Generator

**Aim:** To generate simple assembly-like target code from intermediate three-address code instructions.

**Description:**  
For each intermediate code instruction of the form `arg1 op arg2`, the code generator emits:
- `MOV arg1, Ri` — Load the first operand into a register
- `OP arg2, Ri` — Apply the operation with the second operand
- `MOV Ri, RESULT` — Store the result

Supports: `+` → ADD, `-` → SUB, `*` → MUL, `/` → DIV

**File:** `simple_codegenerator.py`

**How to Run:**
```bash
python3 simple_codegenerator.py
# Enter intermediate code lines one by one, type 'exit' to finish
```

**Sample Input:**
```
a+b
c*d
exit
```

**Sample Output:**
```
Target Code Generation
*******
    MOV a, R0
    ADD b, R0
    MOV R0, RESULT
    MOV c, R1
    MUL d, R1
    MOV R1, RESULT
```

---

### Experiment 13 — DAG Construction

**Aim:** To construct a Directed Acyclic Graph (DAG) for a basic block to identify common subexpressions and enable code optimization.

**Description:**  
A DAG for a basic block eliminates redundant computations:
- Leaf nodes represent identifiers or constants
- Interior nodes represent operations
- If two computations produce the same result, they share the same node in the DAG

**Files:** `DAG.py`, `input.txt`

**Input Format (`input.txt`):**
```
A=x+y
B=A*z
C=B/x
```

**How to Run:**
```bash
python3 DAG.py
```

**Sample Output:**
```
Label  Data  Left  Right
A      +     x     y
B      *     A     z
C      /     B     x
```

---

### Experiment 14 — Dataflow Analysis

**Aim:** To perform reaching definitions dataflow analysis on a control flow graph using iterative fixed-point computation.

**Description:**  
Computes **IN** and **OUT** sets for each basic block:
- **GEN[B]:** Definitions generated within block B
- **KILL[B]:** Definitions killed (overwritten) within block B
- **IN[B]** = union of OUT sets of all predecessor blocks
- **OUT[B]** = GEN[B] ∪ (IN[B] − KILL[B])

Iterates until no IN or OUT set changes (fixed point reached).

**Files:** `dataflow_analysis.py`, `input.txt`

**Input Format (`input.txt`):**
```
4        ← number of blocks
B1
B2
B3
B4
B1 B2    ← edges (predecessor → successor)
B2 B3
B3 B4
B2 B4
```

**How to Run:**
```bash
python3 dataflow_analysis.py
```

---

### Experiment 15 — Stack Storage Allocation

**Aim:** To simulate stack-based storage allocation used in managing activation records at runtime.

**Description:**  
Simulates a call stack with:
- `push <variable>` — Allocates a variable on the stack (simulates function call / variable declaration)
- `pop` — Deallocates the top variable (simulates function return / scope exit)
- Detects **Stack Underflow** when popping from an empty stack

Prints the stack state after every operation.

**Files:** `stack.py`, `input.txt`

**Input Format (`input.txt`):**
```
push A
push B
push C
pop
push D
pop
```

**How to Run:**
```bash
python3 stack.py
```

**Sample Output:**
```
Stack Storage Allocation

PUSH A -> Stack: ['A']
PUSH B -> Stack: ['A', 'B']
PUSH C -> Stack: ['A', 'B', 'C']
POP C  -> Stack: ['A', 'B']
PUSH D -> Stack: ['A', 'B', 'D']
POP D  -> Stack: ['A', 'B']
```

---

## 📁 Repository Structure

```
sriram_compiler_lab/
├── README.md
├── Experiment_1/
│   ├── simple.l              ← Flex lexer specification
│   └── simple.y              ← Bison parser specification
├── Experiment_2/
│   └── re_to_nfa.c
├── Experiment_3/
│   └── nfa_to_dfa.c
├── Experiment_4/
│   ├── left_recursion.py
│   ├── left_factoring.py
│   └── grammar_input.txt
├── Experiment_5/
│   ├── first_follow.py
│   └── grammar_input.txt
├── Experiment_6/
│   └── ll_1.c
├── Experiment_7/
│   ├── shift reduce parsing.py
│   └── input.txt
├── Experiment_8/
│   └── leading_trailing.py
├── Experiment_9/
│   ├── LR0.py
│   └── grammar.txt
├── Experiment_10/
│   ├── intermediate_code.py
│   ├── postfix_to_prefix.py
│   └── input.txt
├── Experiment_11/
│   └── Quad_triple.py
├── Experiment_12/
│   └── simple_codegenerator.py
├── Experiment_13/
│   ├── DAG.py
│   └── input.txt
├── Experiment_14/
│   ├── dataflow_analysis.py
│   └── input.txt
└── Experiment_15/
    ├── stack.py
    └── input.txt
```

---

*Compiler Design Lab — Sriram M*
