Welcome to the isa68k-database wiki!

# Definitions

> To be grouped in some way at a later point

## Formal and effective mnemonic

The **formal mnemonic** is the value extracted from the `Mnemonic` columns from following databases : integer instruction, coprocessor instructions, supervisor NOT MMU instruction, ...

It is qualified as _formal_ because value with suffix `cc`, like `Bcc`, and/or prefix `cp`, like `cpGEN` and `cpBcc`, MUST have the prefix and/or suffix replaced by another sequence of characters.

For example, for `cpBcc` in actual assembly source, `cp` would be replaced with `F` to target the default FPU coprocessor, and then `cc` would be replaced by one of the valid condition code of the FPU.

The result of such substitutions will give an **effective mnemonic**. For most mnemonics, the formal mnemonic is the same as the effective mnemonic.

In other words, effective mnemonics are used in a source file, and each effective mnemonic is linked to a formal mnemonic.

### Ordering for indexation and identification

Formal and effective mnemonics are indexed separately to be associated with an index number serving as an ID.

The ordering rules : 
* The first group is the union of Integer instruction and Supervisor NOT MMU instructions
* Then comes the general coprocessor instructions.
* Then comes the FPU specific instructions (when the database is done)
* Then comes the MMU specific instructions (when the database is done)
* Inside a group, all the mnemonics are ordered by alphabetic order.

### Data model

The database of formal mnemonic will have the following columns : 

* `FMEMID`, primary key : formal mnemonic id, a 1-based sequence of integers
* `NAME`, indexable and unique : the formal mnemonic, in whole uppercase, e.g. `CPBCC`
* `NAME_PRINT` : the formal mnemonic with proper casing for a human reader, e.g. `cpBcc`

The database of effective mnemonic will have the following columns : 

* `EMEMID` : effective mnemonic id, a 1-based sequence of integers
* `NAME` : the effective mnemonic, in whole uppercase, e.g. `BEQ`
* `FMEMID` : formal mnemonic id, the key to the formal mnemonic







