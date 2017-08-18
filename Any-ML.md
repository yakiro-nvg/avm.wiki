# Any Machine Language

The `AVM` is a stack machine that relies on a load-time-efficient binary format
called `AVM-chunk`, or `chunk` for short. The bytecode `chunk` is self-contained,
that includes both code (instruction) and data that a module needs to execute.
Of course, there are dependencies between modules which can't be resolved until
linking time, just for clarification. In order to produce `chunk`, there is tiny
`assembler` library inside of `AVM` runtime named `aasm_t`. However, that isn't
easy to work with cause you need to manually manage a lot of low-level things.
The `Any-ML` or `AML` is a machine language which sits just above of `AVM-chunk`,
that targets to lower the curve to works on `AVM`.

## The prototype

Module, function, and nested-function in `AVM` sharing the same data structure,
which is called `prototype`. We will not go to details here cause that already a 
little bit low-level. At this moment, what we need to know about `prototype` is
that just consist of compile time value pools and instruction. The reason behinds
these pools is very simple too. Technically, instruction size is fixed 32-bits,
minus opcode so we only have 24-bits for operands, that won't fit for things like
big integer, real value, long string etc. Therefore, instead of dynamically sized
instruction, we move these values to a pool and using an index referring to that 
values from the instruction, 24-bits index is *enough*, is it?.

## Pseudo bytecode chunk

A simple *hello world* program:

```lua
module hello

function greeting(@arg1)
    .import    io.println
    .import    string.concat
    .const     "hello "

    imp  0  -- io.println
    imp  1  -- string.concat
    llv -1  -- @arg1
    ldk  0  -- "hello "
    ivk  2  -- string.concat("hello ", @arg1)
    ivk  1  -- io.println("hello @arg1")
    ret
end
```

## Our machine language

As you see from pseudo-code above, we need to manually manage the pools, allocate
and remember the index by our-self. That already over simpler example cause in the
real world we need to manage "string" index to, that is another level of indirect.
That why needs `AML`, which is still low-level but smarter. That isn't only shorter,
but also easier to understands even without any comment. While at the same time it
remains low-level, which produces the same bytecode as using pseudo-code or `aasm_t`
library.

```lua
module hello

function greeting(name)
    imp io.println
    imp string.concat
    llv name
    ldk "hello "
    ivk 2
    ivk 1
    ret
end
```

Nested prototype:

```lua
module hello

function greeting(name)
    function hello()
        ldk "hello "
        ret
    end
    imp io.println
    imp string.concat
    llv name
    cls hello
    ivk 0
    ivk 2
    ivk 1
    ret
end
```

## References

- [No frills introduction to Lua.](http://luaforge.net/docman/83/98/ANoFrillsIntroToLua51VMInstructions.pdf)