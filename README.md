Agent OS checkpoint 背景调查，现存技术方案，挑战与解决方案:
(1) The volume of content checkpoints is large:
Solution: 基于语义（面向结果）的checkpoint.
(2）agent复杂依赖关系、参数、事物、token信息存储在不同的存储层级和介质上（cache, dram, ssd, nvm, HDDs, remote storage）
Solution: 面向agent 粒度的checkpoint。
(3）Agent不同状态参数更新频率在时间尺度上显著不同。
Solution: 事件驱动型checkpoints
(4) Agent failure 存在延时性。
Solution: require multiple checkpoints（指数回滚恢复）

++++++++ 2026-12-28 to 2027-01-3 ++++++++++++
(1) PPT 编写
(2) 
