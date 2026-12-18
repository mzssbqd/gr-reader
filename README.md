# gr-reader

用于 **GNU Radio 3.10** 的 RFID Gen2 读写器扩展模块。它从接收端的复数采样中截取标签回复，解码 RN16 和 EPC，并用 RN16 生成下一条 ACK。做多载波实验时，可以单独设置 ACK 后连续波的频率分量和幅度。

仓库提供三个 C++ 信号处理块、Python 绑定和 GNU Radio Companion（GRC）模块定义。你需要在自己的流图里接入采样源和发射链路。当前仓库没有可直接运行的整机流图。

## 三个块怎么接

```text
接收端 I/Q ──► gate ──► tag_decoder ── RN16 (float) ──► reader ──► 发射基带 (float)
                            └──────── dbg (complex) ──► 调试或 Null Sink
```

| GRC 模块 | 在一轮盘点中做什么 |
| --- | --- |
| [gate](lib/gate_impl.cc) | 根据读写器状态截取 RN16 或 EPC 回复窗口，将复数采样送给解码器 |
| [tag_decoder](lib/tag_decoder_impl.cc) | 同步标签前导码，解码 RN16，检查 EPC 的 CRC 并更新盘点统计 |
| [reader](lib/reader_impl.cc) | 生成 Query、QueryRep 和 ACK 等波形，输出实数基带幅度序列 |

**接线时注意两个端口。** `reader` 的输入要接 `tag_decoder` 的第 0 路输出。解码器的第 1 路是复数调试流，不看调试信号时接一个 Complex 类型的 Null Sink。EPC 结果保存在统计信息中，可以调用读写器实例的 `print_results()` 查看。

这三个块通过 [reader_state](lib/global_vars.cc) 共享盘点状态，由 `gate` 初始化。在同一进程里创建多组块时，它们会共享这份状态。

## 构建与安装

准备 C/C++ 编译器、CMake、GNU Radio 3.10 开发文件，以及与 GNU Radio 匹配的 Python 3、NumPy 和 pybind11。以下命令使用 CMake 3.15+ 的命令行语法。请在可写的 GNU Radio 环境中运行。

```sh
git clone https://github.com/mzssbqd/gr-reader.git
cd gr-reader
prefix="$(gnuradio-config-info --prefix)"
cmake -S . -B build-local -DCMAKE_PREFIX_PATH="$prefix" \
  -DCMAKE_INSTALL_PREFIX="$prefix" -DENABLE_PYTHON=ON -DENABLE_DOXYGEN=OFF
cmake --build build-local --parallel
cmake --install build-local
```

仓库中的 `build/` 带有已有的 CMake 缓存，新构建请使用单独的目录。若 CMake 找不到 `GnuradioConfig.cmake`，先确认已安装开发文件，再用 `-DGnuradio_DIR=...` 指向包含该文件的目录。

### 不接硬件，先检查绑定

在同一个环境中执行以下命令。三个名字都能打印出来，说明当前 Python 能找到编译后的模块。

```sh
python3 - <<'PY'
from gnuradio import reader

for name in ("gate", "tag_decoder", "reader"):
    print(name, getattr(reader, name))
PY
```

重新打开 GRC，在 **reader** 分类下查找这三个块。若 Python 能导入模块但 GRC 列表为空，检查安装前缀下的 `share/gnuradio/grc/blocks/` 是否包含[三个块的 YAML 定义](grc/)。

## 对比单载波与多载波

先把 `gate` 和 `tag_decoder` 的 `sample_rate` 设为实际输入采样率。两个块的 GRC 默认值分别是 **2 MHz** 和 **25 MHz**，直接相连时需要手动统一。发射端的 `dac_rate` 决定波形的采样间隔。

以 `dac_rate = 25e6` 为例，保持其他参数不变，比较 ACK 后的两段波形。

| 参数 | 普通连续波 | 三个附加频率分量 |
| --- | --- | --- |
| `num_sines` | `0` | `3` |
| `freqs`（Hz） | `[]` | `[5e6, 7e6, 9e6]` |
| `amps`（线性幅度） | `[]` | `[0.2, 0.2, 0.2]` |

把两个数组的长度都设为 `num_sines`。实现会按这个数量直接访问数组。右栏对应 [GRC 的默认参数](grc/reader_reader.block.yml)，基线幅度为 `1 − 3 × 0.2 = 0.4`。三个余弦分量从第一个样点以零相位开始叠加，因此首个样点的理论幅度为 `1.0`。

## 源码入口

- [include/gnuradio/reader/](include/gnuradio/reader/) 定义公开接口和共享状态，[lib/](lib/) 实现接收门控、解码和发射状态机。
- [python/reader/bindings/](python/reader/bindings/) 把 C++ 工厂函数暴露给 Python，[grc/](grc/) 定义对应的端口与参数。
- [CMakeLists.txt](CMakeLists.txt) 控制构建和安装。关闭 `ENABLE_PYTHON` 会同时跳过 Python 绑定和 GRC 定义。
