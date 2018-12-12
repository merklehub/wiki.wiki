# Roadmap
## 1. 短期（调研，总结，学习分享，写文档，发paper, 1~2 周）:
！！这个阶段的最终deliverable 是submit 给ethresearch 和 vitalik 我们的设计，得道社区和大牛的反馈
1. 在merklehub(或其他方案来绕过DA问题)假设下的generalized plasma 实现设计模式/标准(EIP?)
- High level design 和 Assumption
- 调整文档结构

2. 完成初步的调研和整理，团队达到认知的共识(分头调研，总结分享，全体共识):
- a. 现有Plasma XXX的实现和创新点的整理(highlight of these approaches，如果没有DA问题，会更简单么？)：
  - Plasma MVP
  - More Viable Plasma
  - Plasma Cash
  - Plasma XT
  - Plasma Debit
  - Plasma Snapp
  - Plasma EVM 2.0
  - Plasma Leap
- b. 以太坊基础:
  - Merkle Tree Basics（DONE）
  - Generate Merkle Proofs for: 
    1. inclusion 
    2. exclusion 
    3. valid state transition（TODO）
  - Ethereum Transaction 在主链中的执行过程（TODO）

## 2. 中期 (实现merklehub 的标准和mvp实现 2~3周):
！！假设第一阶段顺利（trustless centralized solution for DA problem）
1. Generalized plasma样本实现（对标准/模式的应用）
2. Merklehub 的标准设计稿（EIP?）

## 3. 长期（实现vm和编译层的工具链，使plasma-ification 过程frictionless, 6个月？）