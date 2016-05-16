# LispKit Bytecode Instructions

## Stack management

| Instruction           | Explanation |
|:----------------------|:------------|
| `pop`                 | Drops the top element from stack. |
| `dup`                 | Duplicates the top element on the stack. |
| `swap`                | Swaps the top two elements on the stack. |
| `alloc`&nbsp;_n_      | Pushes `n` undefined values onto the stack. |
| `reset`&nbsp;_o_,_n_  | Replaces `n` values on the stack with the undefined value starting from frame pointer offset `o`. |

## Constants

| Instruction              | Explanation |
|:-------------------------|:------------|
| `push_undef`             | Pushes the _undefined value_ onto the stack. |
| `push_eof`               | Pushes the _EOF value_ onto the stack. |
| `push_null`              | Pushes value _null_ (empty list) onto the stack. |
| `push_true`              | Pushes value _true_ onto the stack. |
| `push_false`             | Pushes value _false_ onto the stack. |
| `push_fixnum`&nbsp;_n_   | Pushes the fixnum _n_ onto the stack. |
| `push_bignum`&nbsp;_bn_  | Pushes the bignum _bn_ onto the stack. |
| `push_rat`&nbsp;_r_      | Pushes the rational number _r_ onto the stack. |
| `push_bigrat`&nbsp;_br_  | Pushes the given bigrat number _br_ onto the stack. |
| `push_flonum`&nbsp;_x_   | Pushes the flonum _x_ onto the stack. |
| `push_complex`&nbsp;_cx_ | Pushes the complex number _cx_ onto the stack. |
| `push_char`&nbsp;_ch_    | Pushes the character _ch_ onto the stack. |
| `push_constant`&nbsp;_c_ | Pushes the constant from the constant pool at index _c_ onto the stack. |

## Functions

| Instruction                     | Explanation |
|:--------------------------------|:------------|
| `make_closure`&nbsp;_n_,_f_     | Creates a new closure from a capture list and a code fragment. The capture list is created from the top _n_ elements on the stack. _f_ is an index into the list of code fragments of the currently executed code. |
| `make_frame`                    | Pushes a new stack frame onto the stack. |
| `call`&nbsp;_n_                 | Calls a procedure with _n_ arguments. |
| `tail_call`&nbsp;_n_            | Calls a procedure with _n_ arguments. This instruction is used for tail calls and does not require a new frame to be pushed. |
| `apply`&nbsp;_n_                | This instruction expects on the stack a function, _n - 1_ individual arguments and an additional list of arguments. apply pushes the elements of the list onto the stack as well and then applies the function to all arguments on the stack. The instruction puts the result of the function application onto the stack. |
| `return`                        | Returns from the currently executed procedure. |
| `assert_arg_count`&nbsp;_n_     | Checks that there are exactly _n_ arguments on the stack. |
| `assert_min_arg_count`&nbsp;_n_ | Checks that there are at least _n_ arguments on the stack. |
| `collect_rest`&nbsp;_n_         | Collects the arguments exceeding _n_ into a list. |
| `compile`                       | Compiles the expression on top of the stack creating a thunk (a procedure without arguments) which is left on top of the stack. |

## Macros

| Instruction                 | Explanation |
|:----------------------------|:------------|
| `make_syntax`               | Pops a syntax transformer function off the stack, creates a special form from it and pushes it onto the stack. |

## Promises

| Instruction                 | Explanation |
|:----------------------------|:------------|
| `make_promise`&nbsp;_n_,_f_ | Creates a promise on the stack whose value will be computed by executing a closure that consists of _n_ captured variables (on the stack), and the code fragment at index _f_. |
| `force`                     | Forces the value of the promise on top of the stack. If the promise has been evaluated already, push the value onto the stack and skip the next instruction (which is typically a `store_in_promise` instruction). |
| `store_in_promise`          | Stores the value on top of the stack in the promise of the second top-most value on the stack. The promise gets removed from the stack. |

## Variables

| Instruction                       | Explanation |
|:----------------------------------|:------------|
| `make_local_variable`&nbsp;_o_    |  Creates a new variable, pops an expression from the stack and assignes the variable this expression as its initial value. The variable is then stored at the location specified by the frame pointer offset _o_. |
| `make_variable_argument`&nbsp;_n_ | Creates a new variable and assignes the variable the expression at the location specified by the frame pointer offset _o_. The variable is then stored at the location specified by the frame pointer offset _o_; i.e. this instruction swaps a value on the stack with a variable with the same value. |

## Bindings

| Instruction                    | Explanation |
|:-------------------------------|:------------|
| `push_global`&nbsp;_c_         | TODO |
| `set_global`&nbsp;_c_          | TODO |
| `define_global`&nbsp;_c_       | TODO |
| `push_captured`&nbsp;_d_       | TODO |
| `push_captured_value`&nbsp;_d_ | TODO |
| `set_captured_value`&nbsp;_d_  | TODO |
| `push_local`&nbsp;_o_          | TODO |
| `push_local_value`&nbsp;_o_    | TODO |
| `set_local_value`&nbsp;_o_     | TODO |

## Control flow

| Instruction              | Explanation |
|:-------------------------|:------------|
| `branch`&nbsp;_i_        | TODO |
| `branch_if`&nbsp;_i_     | TODO |
| `branch_if_not`&nbsp;_i_ | TODO |
| `and`&nbsp;_i_           | TODO |
| `or`&nbsp;_i_            | TODO |

## Equivalences

| Instruction        | Explanation |
|:-------------------|:------------|
| `eq`               | TODO |
| `eqv`              | TODO |
| `equal`            | TODO |

## Containers

| Instruction              | Explanation |
|:-------------------------|:------------|
| `list`&nbsp;_n_          | TODO |
| `cons`                   | TODO |
| `car`                    | TODO |
| `cdr`                    | TODO |
| `vector`&nbsp;_n_        | TODO |
| `list_to_vector`         | TODO |
| `vector_append`&nbsp;_n_ | TODO |
| `is_vector`              | TODO |

## Math

| Instruction       | Explanation |
|:------------------|:------------|
| `fx_plus`         | TODO |
| `fx_minus`        | TODO |
| `fx_mult`         | TODO |
| `fx_div`          | TODO |
| `fl_plus`         | TODO |
| `fl_minus`        | TODO |
| `fl_mult`         | TODO |
| `fl_div`          | TODO |

## Miscellaneous

| Instruction           | Explanation |
|:----------------------|:------------|
| `noop`                | TODO |
| `push_current_time`   | TODO |
| `display`             | TODO |
| `newline`             | TODO |
