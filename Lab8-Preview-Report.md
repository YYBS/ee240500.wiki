# Topics
Linux device driver

# Introduction
1. 裝置驅動程式（英語：device driver），簡稱驅動程式（driver），是一個允許高階（High level）電腦軟體（computer software）與硬體（hardware）互動的程式，這種程式建立了一個硬體與硬體，或硬體與軟體溝通的介面，經由主機板上的匯流排（bus）或其它溝通子系統（subsystem）與硬體形成連接的機制，這樣的機制使得硬體裝置（device）上的資料交換成為可能。

3.gdbserver is a computer program that makes it possible to remotely debug other programs.[1] Running on the same system as the program to be debugged, it allows the GNU Debugger to connect from another system; that is, only the executable to be debugged needs to be resident on the target system ("target"), while the source code and a copy of the binary file to be debugged reside on the developer’s local computer ("host"). The connection can be either TCP or a serial line

# Related parts of our lab
我們要在不同系統上執行debug程式

# Questions about the topic or our lab
不太懂gdbserver，為什麼debug要在其他系統做?這樣有什麼好處嗎
# Topics
GPIO and I2C

# Introduction
1. GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO），如當clk generator, chip select等。
1. I²C（Inter-Integrated Circuit）字面上的意思是積體電路之間，它其實是I²C Bus簡稱，所以中文應該叫積體電路匯流排，它是一種串列通訊匯流排，使用內送流量備援容錯機制從架構，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。I²C的正確讀法為"I-squared-C" ，而"I-two-C"則是另一種錯誤但被廣泛使用的讀法。自2006年11月1日起，使用I²C協定已經不需要支付專利費，但製造商仍然需要付費以取得I²C從屬裝置位址。


# Related parts of our lab
我們利用QEMU來模擬不同環境

# Questions about the topic or our lab
系統模擬什麼時候很重要?