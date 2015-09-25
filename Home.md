## 第二章
### for 迴圈
__ Page 17 __

i = i + 1

i += 1

JSLint提示你這麼做；原因是他對 ++ 和 -- 提示「過度使用伎倆」（excessive trickiness）。如果你不同意這點，你可以將JSLint的設定值plusplus設為false（預設為true）。

## 第三章
### 物件實字
__ Page 42 __

「空白物件（blank object）」和「空物件（empty object）」只是為了簡化，Javascript裡並沒有真正空的物件，即使是最簡單的 {} 物件也會有繼承自Object.prototype的屬性和方法。而「空」物件我們將解釋為，一個物件，除了繼承來的屬性之外沒有自己的屬性。