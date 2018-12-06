[Overview](https://atlas.mindmup.com/qiaoliang/webassembly/index.html)

[Awesome WebAssembly](https://github.com/mbasso/awesome-wasm/blob/master/README.md)

[Best WASM Doc](https://developer.mozilla.org/en-US/docs/WebAssembly/Understanding_the_text_format)

[Official WASM Doc(no good)](http://webassembly.org)

[-->WASM+eWASM看这篇就好，Google翻译一下](https://blockchain.gunosy.io/entry/2018/06/20/155726#%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)

[eWASM EIP / EVM 2.0](https://github.com/ethereum/EIPs/issues/48)

[-->eWASM official design doc](https://ewasm.readthedocs.io/en/mkdocs/README/)

[eWASM Intro](https://github.com/ethereum/wiki/wiki/EWasm-compendium)

[Why eWASM Video by Alex Beregszaszi](https://www.youtube.com/watch?v=gJLVTG7uI5o)

Tools:
https://wasdk.github.io/WasmFiddle/

https://webassembly.studio/
### C++
```cpp
int factorial(int n) {
  if (n == 0)
    return 1;
  else
    return n * factorial(n-1);
}
```
### Binary Format
```
20 00
42 00
51
04 7e
42 01
05
20 00
20 00
42 01
7d
10 00
7e
0b
```
### Text Format (s-expression WAT (WebAssembly Text-format))
```lisp
get_local 0
i64.const 0
i64.eq
if i64
    i64.const 1
else
    get_local 0
    get_local 0
    i64.const 1
    i64.sub
    call 0
    i64.mul
end
```
[推荐-->More on text format](https://www.youtube.com/watch?v=CfdmzVos1Fs) 

# WebAssembly Notes
(WASM)
```javascript
//js, 可以直接复制到browser console 里试一试
code = [
	 0x00,0x61,0x73,0x6D,0x01,0x00,0x00,0x00
	,0x01,0x87,0x80,0x80,0x80,0x00,0x01,0x60
	,0x02,0x7F,0x7F,0x01,0x7F,0x03,0x82,0x80
	,0x80,0x80,0x00,0x01,0x00,0x07,0x87,0x80
	,0x80,0x80,0x00,0x01,0x03,0x61,0x64,0x64
	,0x00,0x00,0x0A,0x8D,0x80,0x80,0x80,0x00
	,0x01,0x87,0x80,0x80,0x80,0x00,0x00,0x20
	,0x00,0x20,0x01,0x6A,0x0B];
// 所有的WASM code都是以module 为单位的，module是无状态的
module = new WebAssembly.Module(Uint8Array.from(code))
// 初始化，instance 是有状态的
instance = new WebAssembly.Instance(module)
instance.exports.add(3, 5)
```
[推荐-->Working with Modules](https://hacks.mozilla.org/2017/02/creating-and-working-with-webassembly-modules/)

![Compiling](https://2r4s9p1yi1fa2jd7j43zph8r-wpengine.netdna-ssl.com/files/2017/02/04-03-toolchain07.png)

[推荐-->Annotated WASM code](https://rsms.me/wasm-intro)

![Anatomy of Module](https://rsms.me/res/wasm/overview.svg)

## Overview
WebAssembly Quick Introduction:
- Basics
- Tutorials

WebAssembly and Ethereum:
- Parity WASM
- eWASM (EVM 2.0)

### Basics

- “WASM is a binary that you can run with a web browser.”
- “Fast”
- “C / C ++ / Rust etc can be compiled from various languages ​​(because there is a WASM backend in LLVM).”

https://atlas.mindmup.com/qiaoliang/webassembly/index.html
https://webassembly.org
https://github.com/sunfishcode/wasm-reference-manual
https://nulab-inc.com/ja/blog/nulab/basic-webassembly-begginer/
https://github.com/mbasso/awesome-wasm
https://github.com/chai2010/awesome-wasm-zh
https://atlas.mindmup.com/qiaoliang/webassembly/index.html


### WebAssembly Tutorials
- C/C++/Rust/Golang -> .wasm
- Load and invoke in JS

https://medium.freecodecamp.org/get-started-with-webassembly-using-only-14-lines-of-javascript-b37b6aaca1e4
https://medium.com/@BenedekGagyi/the-simplest-way-to-get-started-with-webassembly-1f92f6f90d24
https://medium.com/@MadsSejersen/webassembly-the-missing-tutorial-95f8580b08ba
https://rustwasm.github.io/book

### Other WASM VM/Engine
- “The execution environment of WASM is called the WASM engine, which is a 32 or 64 bit stack machine.”

- Parity wasmi: https://github.com/paritytech/wasmi
- Wasm in Go: https://github.com/go-interpreter/wagon (for Geth)
- Wasm in Cpp: https://github.com/ewasm/hera (for cpp-ethereum)
- PR for Geth support: https://github.com/ethereum/go-ethereum/pull/16957

###  Parity WASM
https://github.com/paritytech/pwasm-tutorial
Running Rust Contracts on Kovan with WASM https://www.youtube.com/watch?v=Adcn-L59LRs


#  eWASM(EVM 2.0)
Goals of the ewasm project
- To provide a specification of ewasm contract semantics and the Ethereum interface
- To provide an EVM transcompiler, preferably as an ewasm contract
- To provide a metering injector, preferably as an ewasm contract
- To provide a VM implementation for executing ewasm contracts
- To implement an ewasm backend in the Solidity compiler
- To provide a library and instructions for writing contracts in Rust
- To provide a library and instructions for writing contracts in C

![eWASM design](https://cdn-ak.f.st-hatena.com/images/fotolife/n/nrryuya/20180620/20180620153714.png)
In short, Ethereum's Smart Contract execution mechanism is changed from：
`a mechanism that executes the EVM code by EVM`
==>
`mechanism that runs a subset of WebAssembly for Ethereum called eWASM on the eWASM VM`

`Because WASM is backed by pros from Google, Mozilla, Microsoft.. EVM is more amature..`

https://blockchain.gunosy.io/entry/2018/06/20/155726#%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB
http://takenobu-hs.github.io/downloads/ethereum_evm_illustrated.pdf
https://github.com/ewasm/design

### EVM 1.0 Can be better:
- 256 bit stack item, choice with great compromise
- EVM's own high-level instructions, hard to compile from a general language
- Calculate gas at runtime, slow

```golang
//https://github.com/ethereum/go-ethereum/blob/master/core/vm/interpreter.go#L243
	cost, err = operation.gasCost(in.gasTable, in.evm, contract, stack, mem, memorySize)
	if err != nil || !contract.UseGas(cost) {
		return nil, ErrOutOfGas
	}
```
### WASM is great:
- Fast ([why](https://hacks.mozilla.org/2017/02/what-makes-webassembly-fast/))
- great ecosystem
- extensible(run evm in browser, easy to add opcode without hard fork)

### Contracts at eWASM:
Although contracts will be written in WASM, it is necessary to apply some constraints to use with Ethereum, and it is necessary to satisfy the following specifications.
Do not use floating point
Imported only the module of Ethereum Environment Interface 
export two symbols, main and memory
- main: Functions executed by the VM
- memory: Memory space written by the EEI module

### Metering in eWASM
##### Gas Prices
In ewasm we will introduce sub-gas units so that each EVM1 opcode's transcompiled equivalent ewasm's gas cost is less then the original EM1 opcode's cost. 

##### Fee Schedule
Fees are charged in three different ways: - running opcodes - expanding memory - calls to EEI methods
[official doc](https://ewasm.readthedocs.io/en/mkdocs/fee_schedule/)

##### Gas vs. Particles
The current gas handling fields do not offer the precision needed assuming that running WASM opcodes takes significantly less processing power compared to EVM1 opcodes.

Rationale: EVM1 opcodes operate on 256-bits of data, while WASM opcodes are limited to at most 64-bits, which results in executing four instructions in the best case to match EVM1. Most arithmetic instructions in EVM1 cost 3 gas, which would amount to 0.75 gas for most 64-bit WASM instructions.

Internally, ewasm gas measurements should be recorded in a 64 bit variable with 4 decimal digits precision. We call this particles. It is a minor implementation detail actually using integers and converting the below gas costs appropriately.

When converting the particles count to Ethereum gas, it has to be divided by 10000 and has to be rounded up. If the result is less than 0, then it should equal to 1.

[gas official design doc](https://ewasm.readthedocs.io/en/mkdocs/determining_wasm_gas_costs/)

##### Metering
the act of measuring execution cost in a deterministic way

##### Metering injector
a transformation tool inserting metering code to an ewasm contract
```javascript
const branching_ops = new Set(['end', 'br', 'br_table', 'br_if', 'if', 'else', 'return', 'loop'])
cost_table = {
  'op': cost
}
const code = [...opcodes]
const segments = []
let current_segment = []

for (let op in code) {
  current_segment.push(op)
  if (branching_ops.has(op)) {
    segments.push(current_segment)
    current_segment = []
  }
}

// Metering!
metered_segments = segments.map(segment => {
  let cost_of_segment = segment.reduce((sum, op) => {
    return sum + cost_table[op]
  }, 0)

  return getMeterStatement(cost_of_segment).concat(segment)
})

metered_code = metered_segments.reduce(a, b => {
  return a.concat(b)
},[])
```
### Metering Code Injection Example
###### Basic
```lisp
(module
  (fun
    i64.const 1 ;; +1
    drop        ;; +1
    end         ;; +1
  )
)
This code can be transformed to
```lisp
(module
  (type (func))
  (type (func (param i64)))

  (import "ethereum" "useGas" (func $meter (type 1)))
  (func (type 0)
    i64.const 5 ;; 3 +  2 the cost of metering  
    call $meter
    i64.const 1 
    drop       
    end       
  )
```
###### Conditionals
```lisp
(module
  (func $fac (param i64) (result i64)
    (if i64
      (i64.lt_s (get_local 0) (i64.const 1))
      (then (i64.const 1))
      (else
        (i64.mul
          (get_local 0)
          (call $fac
            (i64.sub
              (get_local 0)
              (i64.const 1)))))))
  (export "fac" (func $fac)))
```
This code can be transformed to
```lisp
(module
  (type $type0 (func (param i32) (result i32)))
  (type $type1 (func (param i32)))
  (import $meter "metering" "usegas"  (param i32))
  (export "fac" $func1)
  (func $func1 (param $var0 i32) (result i32)
    i32.const 211
    call $meter
    get_local $var0
    i32.const 1
    i32.lt_s
    if i32
      i32.const 180
      call $import0
      i32.const 1
    else
      i32.const 420
      call $meter
      get_local $var0
      get_local $var0
      i32.const 1
      i32.sub
      call $func1
      i32.mul
    end
  )
)
```
[metering by branch](https://ewasm.readthedocs.io/en/mkdocs/metering/)

### Ethereum Environment Interface (EEI):
EEI is an API for eWASM contracts to access Ethereum. 
It is implemented as a WebAssembly Module, imported in eWASM and used. 

Specifically, there are getBalance to get the balance of a specific account in Ethereum, call to send a message to your account, and so on. Although 
these processes were originally implemented as instructions of EVM 1, there is no such instruction naturally in WASM, so it is a specification to import as a module.
[official design doc on EEI](https://github.com/ewasm/design/blob/master/eth_interface.md)

### System Contract
It is a contract used by eWASM VM. 
Like precompiles in EVM1, eg. ECRECOVER, SHA256

#### Sentinel Contract
When deploying a contract, the VM calls it and does the following:
1 Check if the code is in the specification of eWASM
2 Insert gas calculation logic
3 Preamble to prepare for deployment preparation OK

#### EVM Transcompiler
Transfer the bytecode of EVM 1 to eWASM.
The VM calls if EVM 1 is not supported.
With this System Contract, if you support future clients only eWASM, you can also contract existing EVM code

### EVM-C: Portable API for Ethereum Virtual Machines
https://www.youtube.com/watch?v=fps6cSoJxpQ&t=7s

![EVM-C](https://cdn-ak.f.st-hatena.com/images/fotolife/n/nrryuya/20180615/20180615211916.png)

1. What it is 
- EVM is the Ethereum Virtual Machine. It's the core of Ethereum
- Geth, Parity, cpp-ethereum.. etc, all the Ethereum Client all have EVMs embedded
- It would be NICE if the clients can communicate with EVM via a clean API instead of embedding them

ethereum/evmc: EVMC – Ethereum Client-VM Connector API: https://github.com/ethereum/evmc

2. How ?
- EVM-C is a C API
- C is portable, accessible from many programming language

3. Why ?
- Polymorphic interface (deciding EVM at runtime, rather than compile time)
- Composing different EVMs behind a clean EVM API (take the better part of different EVMs implemented in different language)﻿

### Interface & Class Design:
1. Ethereum Client Side
- "Context": Used to provide EVM information at runtime
- get_balance(), get_storage(), set_storage(), call...
2. EVM Side
- "EVM": Used to interact with EVM
- create(), destroy(), execute()﻿




