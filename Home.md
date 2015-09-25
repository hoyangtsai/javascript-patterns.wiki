## 第二章
### for 迴圈
__ Page 17 __

i = i + 1

i += 1

JSLint 提示你這麼做；原因是他對 ++ 和 -- 提示「過度使用伎倆」（excessive trickiness）。如果你不同意這點，你可以將 JSLint 的設定值 plusplus 設為 false（預設為true）。

## 第三章
### 物件實字
__ Page 42 __

「空白物件（blank object）」和「空物件（empty object）」只是為了簡化，Javascript裡並沒有真正空的物件，即使是最簡單的 {} 物件也會有繼承自Object.prototype的屬性和方法。而「空」物件我們將解釋為，一個物件，除了繼承來的屬性之外沒有自己的屬性。

__ Page 54 __

Javascript 有五種原始型別：數值、字串、布林、null 和 undefined。除了 null 和 undefined 之外，其餘三種型別都有原始型別包裹物件（primitive wrapper objects）。包裹物件可以使用內建的建構式 Number()、String() 和 Boolean()來建立。

原始數值和數值物件的差異，參考下面的範例：

https://github.com/hoyangt/js-pattern/blob/master/ch3_p55_number_and_object.js