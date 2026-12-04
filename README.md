# instrument

[打开 instrument.ipynb](instrument.ipynb)

基于 AWG1000 测试流程的仪器初始化与截图 Notebook。MDO34、FPL1026、FSPN 和 3458A 各有一个初始化单元和一个截图单元，输出为 PNG。

1. 安装 JupyterLab、PyVISA、NumPy 和 Matplotlib，并在工位安装对应的 VISA 驱动。

   ```powershell
   python -m pip install jupyterlab pyvisa numpy matplotlib
   ```

2. 打开 Notebook，在公共配置中修改 `BASE_PATHS`。`SERIAL_NUMBER` 和 `DUT_CHANNEL` 可用于在保存路径中加入样机与通道标签。
3. 示波器、频谱仪和相噪仪使用现有 AWG1000-TEST 驱动，将 `PROJECT_ROOT` 指向该工程，并在各初始化单元将 `192.0.2.x` 示例地址改为实际地址。3458A 使用 GPIB VISA 资源，默认示例为 `GPIB0::15::INSTR`。
4. 先运行两个公共代码单元，再运行所选仪器的初始化与截图单元。

FPL1026 支持直接输出与放大两种档位，FSPN 支持基带 1% RBW、基带 10% RBW 和相位噪声。3458A 用一批临时电压读数生成趋势图。测量点数和各档量程均可在 Notebook 中修改。
