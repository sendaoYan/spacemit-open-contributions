# spe_clip_2d（FP32 clamp）RVV 适用性扫描：标量/RVV 交叉点

> 模板各字段必填。以下实测均在 SpacemiT K1（riscv64-jdk）上完成。

作者与分工 / Authors and roles

- sendaoYan：全部工作（算子分析、正确性校验、长度扫描基准、报告）。

设备、系统和关键版本 / K1 or K3, OS and software versions

- 设备：SpacemiT K1（主机名 riscv64-jdk，8 核），RVV `VLEN=256 bit`（`csrr vlenb` = 32 B）
- 系统：Deepin 25，Linux `6.6.63-k1-spacemit-66y`（riscv64）
- 编译器：clang 19.1.4（原生 riscv64，自带 `riscv_vector.h`）；CMake 3.31.4；Ninja 1.12.1
- 被测代码：`spacemit-com/spine-kernel` v0.5.0（commit `62613af`，分支 `perf/clip2d`）

## 本次贡献 / Contribution

- 算子：SpineKernel 的 `spe_clip_2d`（逐元素 clamp，FP32，RVV 后端，`e32m8`）。标量语义为 `x < min ? min : (x > max ? max : x)`；RVV 用 `vfmax.vf`/`vfmin.vf` 后按 NaN 掩码 `vmerge` 恢复 NaN。
- 方向：验证优化适用条件（标量/RVV 交叉点）。用自包含脚本编译与仓库一致的 RVV 内层循环 + 标量参考，扫描单行长度 L（1~32768），定位 RVV 相对 scalar 的加速/回退区间。
- 结论：`L≤2` 时 RVV 回退（L=1 慢约 2.5×），`L≥4` 起加速，交叉点在 `L=2` 与 `L=4` 之间；L=8192 附近加速约 28×，之后因数据超出缓存层级回落到约 14×。小长度的固定开销来自 `vsetvl` + NaN 掩码 `vmfne` + `vmerge`。

## 复现方法 / Reproduction

- 代码：`spacemit-com/spine-kernel`，分支 `perf/clip2d`（`benchmarks/kernels/bench_clip_2d.cc` 为细粒度长度扫描基准）。上游代码 PR：https://github.com/spacemit-com/spine-kernel/pull/17
- 正确性与计时使用随报告提交的自包含脚本 `clip_bench.cc`，直接编译与仓库一致的 RVV `ClipRow<float>`（e32m8）与 scalar 参考。构建与运行：

```bash
clang++-19 -O2 -march=rv64gcv_zfh_zvfh_zba -mabi=lp64d \
  -fno-vectorize -fno-slp-vectorize -std=c++17 clip_bench.cc -o clip_bench
./clip_bench
```

- 关键设置：单线程；FP32；`minimum=-1.0f, maximum=1.0f`；scalar 与 RVV 使用同一份输入；`-fno-vectorize -fno-slp-vectorize` 保证标量参考不被编译器向量化。
- 计时方法：预热 5 次；自适应确定迭代次数使单次计时 ≥ 30 ms；每组重复 3 次取中位数（median），单位 µs/次。speedup = scalar 耗时 / RVV 耗时（>1 表示 RVV 更快）。
- 说明：官方整库构建依赖 SpacemiT 工具链（GCC 14.3+/clang 21.1），本 K1 板原生仅有 clang 19.1.4 与 gcc 12.3。故正确性/计时改用与仓库逐字一致的自包含 kernel 校验（clang 19 自带 `riscv_vector.h`，可编译 RVV intrinsics）。

## 实测结果 / Results

- 正确性：`clip_bench` 覆盖 25 种长度（含 NaN、±Inf、以及 1/2/3/7/8/15/16/31/32/33/63/64/65/127/128/129/255/256/257/1024/4096/8192），RVV 与 scalar 逐元素完全一致（0 mismatches）。
- 耗时对比（含回退）：同机、同数据、同预热/计时，3 次取中位数，单位 µs。

| length | scalar (µs) | RVV (µs) | speedup | 结论 |
|---:|---:|---:|---:|---|
| 1 | 0.015 | 0.038 | 0.393 | 回退 2.5× |
| 2 | 0.028 | 0.038 | 0.721 | 回退 |
| 4 | 0.050 | 0.038 | 1.311 | 交叉后加速 |
| 8 | 0.099 | 0.038 | 2.58 | 加速 |
| 16 | 0.193 | 0.038 | 5.04 | 加速 |
| 32 | 0.378 | 0.039 | 9.67 | 加速 |
| 64 | 0.993 | 0.057 | 17.3 | 加速 |
| 128 | 1.987 | 0.120 | 16.6 | 加速 |
| 256 | 3.958 | 0.231 | 17.1 | 加速 |
| 512 | 8.371 | 0.466 | 18.0 | 加速 |
| 1024 | 18.368 | 0.938 | 19.6 | 加速 |
| 2048 | 39.742 | 1.846 | 21.5 | 加速 |
| 4096 | 81.012 | 3.670 | 22.1 | 加速 |
| 8192 | 162.945 | 5.802 | 28.1 | 峰值 |
| 16384 | 251.562 | 18.098 | 13.9 | 缓存回落 |
| 32768 | 498.672 | 33.869 | 14.7 | 缓存回落 |

- 观察：L≤64 时 RVV 耗时基本不变（≈0.038–0.057 µs），说明小长度下 `vsetvl` + NaN 掩码 `vmfne` + `vmerge` 的固定开销占主导；L≥128 起进入访存带宽主导，加速约 17–28×；L≥16384 后因数据量超出缓存层级，加速回落到约 14×。
