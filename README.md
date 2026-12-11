# 資訊安全課程作業（109-2）

淡江大學資訊工程學系「資訊安全」課程作業，實作幾種基礎的加密演算法。

| 檔案 | 演算法 | 語言 | 狀態 |
|---|---|---|---|
| `caesar_algorithm.java` | 凱薩加密：隨機產生 1–26 的位移量，加密後再解密 | Java | 完成 |
| `XOR_encrypt_algorithm.java` | XOR 加密：輸入的二進位字串與金鑰 `01101011` 逐位元 XOR，再 XOR 一次還原 | Java | 完成 |
| `RSA.py` | RSA：隨機產生質數、計算 N 與 φ(N)、挑選 e | Python | 未完成（加解密尚未實作） |

## 執行

```bash
# 凱薩加密：輸入一個英文單字
javac caesar_algorithm.java && java caesar_algorithm

# XOR 加密：輸入一段 8 位元以內的二進位字串，例如 10101010
javac XOR_encrypt_algorithm.java && java XOR_encrypt_algorithm
```
