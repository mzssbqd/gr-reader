# gr-reader

GNU Radio 3.10 的 RFID Gen2 读写器模块。接收端从复数 I/Q 采样中提取标签回复，解码 RN16 和 EPC。发射端根据 RN16 生成 ACK，支持在随后的连续波上叠加多个指定频率和幅度的余弦分量。

仓库提供三个 C++ 处理块、Python 绑定和 GNU Radio Companion（GRC）定义。采样源和发射设备由使用者在流图中接入。

## 信号路径

```text
I/Q ──► gate ──► tag_decoder ── RN16 (float) ──► reader ──► TX (float)
                      └──────── dbg (complex) ──► Null Sink
```

| 处理块 | 输入与输出 |
| --- | --- |
| [gate](lib/gate_impl.cc) | 根据盘点状态截取 RN16 或 EPC 回复窗口，输出复数采样。 |
| [tag_decoder](lib/tag_decoder_impl.cc) | 同步前导码。第 0 路输出 RN16 比特，第 1 路输出复数调试流。EPC 通过 CRC 校验后记入统计。 |
| [reader](lib/reader_impl.cc) | 接收 RN16 比特，生成 Query、QueryRep 和 ACK 等命令的实数基带波形。 |

**接收采样率需要手动统一。** [gate](grc/reader_gate.block.yml) 和 [tag_decoder](grc/reader_tag_decoder.block.yml) 在 GRC 中分别默认使用 2 MHz 和 25 MHz。直接相连时，将两者的 `sample_rate` 都设为输入流的实际采样率。

`tag_decoder` 的两个输出端口都需要连接。调试流可接复数 Null Sink。读取 EPC 及盘点统计时，调用读写器实例的 `print_results()`。同一进程内的处理块共用 [reader_state](lib/global_vars.cc)，由 `gate` 初始化。

## ACK 后的连续波

`dac_rate` 决定发射波形的采样间隔。下表以 25 MHz 为例，右栏使用 [reader 的 GRC 默认参数](grc/reader_reader.block.yml)。

| 参数 | 单载波 | 三个附加频率分量 |
| --- | --- | --- |
| `num_sines` | `0` | `3` |
| `freqs`（Hz） | `[]` | `[5e6, 7e6, 9e6]` |
| `amps`（线性幅度） | `[]` | `[0.2, 0.2, 0.2]` |

`freqs` 和 `amps` 的长度都应等于 `num_sines`，生成波形时按下标逐项读取。三路幅度均为 0.2 时，连续波的基线为 1 − 3 × 0.2 = 0.4。各余弦分量从零相位起振，因此叠加后第一个样点的理论幅度为 1.0。

## 构建与安装

以下命令使用 CMake 3.15 及以上版本。构建环境需要 C/C++ 编译器、GNU Radio 3.10 开发文件，以及配套的 Python 3、NumPy 和 pybind11。安装目标为当前 GNU Radio 的前缀目录，需有写入权限。

```sh
git clone https://github.com/mzssbqd/gr-reader.git
cd gr-reader
prefix="$(gnuradio-config-info --prefix)"
cmake -S . -B build-local -DCMAKE_PREFIX_PATH="$prefix" \
  -DCMAKE_INSTALL_PREFIX="$prefix" -DENABLE_PYTHON=ON -DENABLE_DOXYGEN=OFF
cmake --build build-local --parallel
cmake --install build-local
```

仓库里的 `build/` 包含其他环境生成的 CMake 缓存，因此这里使用 `build-local/`。若 CMake 找不到 GNU Radio，可用 `-DGnuradio_DIR=...` 指定 `GnuradioConfig.cmake` 所在的目录。

### Python 绑定验证

在同一环境中执行以下命令，预期输出三个处理块的名称。此检查无需连接射频设备。

```sh
python3 - <<'PY'
from gnuradio import reader

for name in ("gate", "tag_decoder", "reader"):
    if not callable(getattr(reader, name)):
        raise TypeError(name)
    print(name)
PY
```

重启 GRC 后，三个块应出现在 **reader** 分类下。若该分类缺失，检查安装前缀下的 `share/gnuradio/grc/blocks/` 是否包含 [GRC 定义文件](grc/)。

## 源码

[公开头文件](include/gnuradio/reader/) 定义处理块接口和共享状态，[lib/](lib/) 实现信号处理和协议状态机。[Python 绑定](python/reader/bindings/) 将 C++ 工厂函数暴露给流图。[CMakeLists.txt](CMakeLists.txt) 中的 `ENABLE_PYTHON` 同时控制 Python 绑定和 GRC 定义的安装。
